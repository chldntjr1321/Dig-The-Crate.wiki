# 57 - iTunes 미리듣기 매칭 정확도 개선 + 앨범 전곡 재생

## 작업 요약

컬렉션 추가 시점에 iTunes `collectionId`를 1회 확보해 저장하고, 재생 시점엔 텍스트 검색 없이 `collectionId` 기반 `lookup`으로 트랙을 조회하도록 변경했다. 미니 플레이어의 재생 큐를 "앨범 단위"에서 "평면 트랙 큐"로 확장해 앨범 전곡을 순차 재생하도록 했다.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| 재생 시점엔 텍스트 검색(`getPreviewUrl`) 대신, 컬렉션 추가 시 저장해둔 `itunes_collection_id`로 `lookup` API 호출 | 기존엔 매 재생마다 `term={아티스트} {앨범}`으로 `entity=musicTrack` 검색해 `results[0]`을 그대로 썼는데, 검증이 없어 전혀 다른 아티스트의 곡이 재생되는 문제가 있었다. 앨범 단위 매칭을 추가 시점에 1회만 하고, 이후엔 ID 기반 조회로 바꿔 트랙 단위 오매칭 가능성을 원천 차단했다 |
| 이름 기반 텍스트 비교로 `collectionId` 후보를 검증하는 로직은 도입하지 않음 | 드라이런으로 실제 데이터(10건)에 적용해본 결과, 한글 아티스트명(예: 잔나비)과 iTunes 카탈로그의 로마자 표기(Jannabi) 비교가 항상 실패해 오히려 정상 동작하던 매칭 6건이 깨졌다. 검증 로직 없이 "첫 결과 신뢰" 방식을 유지하는 대신, 검색어 자체의 노이즈(Discogs 동명이인 접미사)를 제거하는 쪽으로 방향을 바꿨다 |
| 재생 큐를 앨범 단위 배열에서 "앨범 id + 트랙 인덱스" 조합으로 관리 | 앨범 하나가 여러 트랙을 갖게 되면서, 큐 이동이 "다음 앨범"뿐 아니라 "같은 앨범의 다음 트랙"까지 처리해야 했다. `currentAlbumId`(#55에서 이미 도입)에 `currentTrackIndex`를 추가해, 앨범 경계에서만 다음/이전 앨범으로 넘어가도록 구현했다 |
| "이전" 버튼이 앨범 경계에서 이전 앨범의 **첫 트랙**으로 이동 (마지막 트랙 아님) | "다음" 버튼과 완전히 대칭인 동작을 유지하기 위한 선택. 이전 앨범의 마지막 트랙으로 보내는 것도 가능했지만, 방향에 따라 진입 트랙이 달라지면 사용자가 큐 위치를 예측하기 어려워질 것으로 판단했다 |
| `itunes_collection_id`가 `null`인 앨범은 카드 재생 버튼을 `disabled` 처리 | 매칭 실패가 확정된 앨범은 클릭 후 lookup을 호출하고 에러를 보여주는 것보다, 애초에 시도 자체를 막는 게 불필요한 API 호출도 없고 사용자 경험도 명확하다 |

---

## 구현 상세

### `services/itunes.ts`
- `findCollectionId(artistName, albumName)`: `entity=album` 검색으로 `collectionId` 1건 조회, 매칭 실패/네트워크 에러 시 `null`
- `getAlbumTracks(itunesCollectionId)`: `lookup?id={id}&entity=song`으로 앨범 전체 트랙을 `trackNumber` 순으로 조회
- 기존 텍스트 검색 기반 `getPreviewUrl` 제거

### `services/collections.ts` / `hooks/useAddCollection.ts`
- `addCollection`에서 `findCollectionId` 호출 결과를 `itunes_collection_id`로 함께 저장

### `hooks/useAlbumTracks.ts`
- `itunesCollectionId`가 바뀌면(다음/이전 앨범 이동) 트랙 전체가 자동 재조회
- `itunesCollectionId`가 `null`이면 쿼리 자체를 실행하지 않고 즉시 빈 배열 반환

### `components/PlayerProvider.tsx`
- `currentAlbumId` + `currentTrackIndex`로 큐 위치 관리, `useAlbumTracks`로 현재 앨범의 트랙을 조회
- `next()`/`prev()`: 같은 앨범 안에선 트랙 인덱스만 이동, 앨범 경계에서 다음/이전 앨범의 첫 트랙으로 이동
- 트랙 조회 완료 후 재생 불가 상태(앨범 매칭 실패 / 해당 트랙 미리듣기 없음)를 렌더 중 값 비교로 감지해 자동 스킵 (기존 #55의 `isNavigating` 패턴 재사용)

### `components/MusicPlayer.tsx`
- 미니 플레이어 트랙명 표시를 `albumName` → `currentAlbum.trackName`으로 변경

### `components/collection/AlbumCard.tsx` / `AlbumCardOverlay.tsx` / `MusicPlayButton.tsx`
- `album.itunes_collection_id === null`이면 재생 버튼에 `disabled` + `title="이 앨범은 미리듣기를 제공하지 않습니다."` 전달
- `AlbumCard`의 클릭 핸들러에도 동일 조건으로 early return 추가 (방어적 코딩)

### `utils/parseDiscogsTitle.ts`
- Discogs 타이틀(`"아티스트 - 앨범"`)을 아티스트명/앨범명으로 분리하는 시점에 동명이인 접미사(`" (2)"`, `" (8)"` 등)를 제거
- 이 함수가 검색 결과 표시, 컬렉션 추가, iTunes 검색어 구성까지 전부 공급하는 단일 지점이라 여기 한 곳만 고치면 전체에 일괄 적용됨

### `services/guestInitialCollection.ts`
- 정적 데이터라 `parseDiscogsTitle`을 거치지 않으므로, 남아있던 `'Psy (7)'`, `'Jennie (8)'` 접미사를 수동으로 정리
- `itunes_collection_id` 값들은 전부 재조회해 검증한 결과 이미 정확해 변경하지 않음

### `hooks/useDiscogsSearch.ts`
- 무한 스크롤 페이지를 합칠 때 `discogs_id` 기준으로 `Map`을 이용해 중복 제거 (아래 트러블슈팅 참고)

---

## 트러블슈팅

### `Jennie (8) - Ruby` 앨범이 항상 다른 아티스트의 곡을 재생함
- **문제**: 저장된 `itunes_collection_id`로 lookup해보니 실제로는 The Weeknd 등이 참여한 "The Idol Episode 4" 싱글을 가리키고 있었음
- **원인**: 검색어(`"Jennie (8) Ruby"`)에 Discogs 동명이인 접미사 `(8)`이 그대로 섞여 들어가면서 iTunes 검색 랭킹이 완전히 틀어졌음. `limit=5`로 후보를 늘려봐도 정답 후보(`JENNIE - Ruby`)가 아예 나타나지 않을 정도로 검색 자체가 오염된 상태였음. 접미사를 뺀 `"Jennie Ruby"`로는 정답이 1등으로 정상 반환됨을 확인
- **해결**: 이름 비교 검증 로직을 추가하는 대신, `parseDiscogsTitle`에서 아티스트명을 만드는 시점에 접미사를 제거해 검색어 자체를 깨끗하게 만듦

### 검색 결과 무한 스크롤 중 React key 중복 경고
- **문제**: 검색 페이지에서 스크롤을 내리던 중 `Encountered two children with the same key` 경고 발생
- **원인**: Discogs `/database/search`가 정렬 파라미터를 무시하고 관련도순으로 조용히 폴백하는 경우가 있는데(`docs/API_GUIDE.md` 기 문서화), 이 정렬이 페이지 경계에서 안정적이지 않아 같은 `discogs_id`가 인접한 두 페이지에 걸쳐 중복 반환될 수 있음. 클라이언트는 페이지들을 `flatMap`으로 단순히 이어붙이기만 해서 중복 제거가 없었음
- **해결**: `useDiscogsSearch`에서 페이지를 합친 뒤 `discogs_id`를 key로 하는 `Map`을 거쳐 중복을 제거하도록 수정. Discogs API 자체의 중복 반환은 고칠 수 없어 클라이언트 측에서 완화하는 방식을 택함

---

## 참고

- [이슈 #57](https://github.com/chldntjr1321/Dig-The-Crate/issues/57)
- [이슈 #55 위키](55-미니-플레이어-이전-다음-곡-이동-재생-큐) — 이번에 확장한 재생 큐 구조의 이전 버전
- 이름 기반 텍스트 검증을 시도했다가 폐기한 과정은 드라이런 스크립트로 실제 컬렉션 10건에 적용해본 결과를 근거로 판단했다 (별도 커밋 없이 콘솔에서 1회 실행 후 폐기)
