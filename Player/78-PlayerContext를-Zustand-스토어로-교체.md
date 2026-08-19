# 78 - PlayerContext를 Zustand 스토어로 교체

## 작업 요약

`PlayerContext`가 재생 상태(`isPlaying`, `currentAlbum` 등)와 액션 함수(`playQueue`, `togglePlay` 등)를 하나의 value로 묶어서 제공해, `playQueue`/`syncQueue` 함수만 쓰는 `AlbumCard`/`MainPage`까지 재생 상태 변경 시마다 불필요하게 리렌더링되던 문제를 해결했다. Context를 여러 개로 쪼개는 방법 대신, 재생 상태/액션을 Zustand 스토어로 이전했다.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| Context를 상태/액션으로 나누는 방법 대신 Zustand 도입 | Context 분리(상태 Context + 액션 Context)로도 `next`/`prev`가 `currentTrackIndex` 등을 클로저로 붙잡아 그 값이 바뀔 때마다 함수 참조가 바뀌고, 같은 액션 Context value에 묶인 다른 함수(`playQueue` 등)까지 덩달아 리렌더링을 유발하는 문제가 남는다. Zustand 액션은 `get()`으로 호출 시점에 최신 상태를 읽어 클로저 문제가 원천적으로 없고, selector로 필드 단위 구독이 가능해 Context처럼 Provider를 계속 쪼갤 필요가 없다 |
| `currentAlbum`을 스토어에 안 넣고 `MusicPlayer`가 직접 계산 | 트랙 조회 컴포넌트(`PlayerPlayabilityCheck`)가 렌더링 도중 계산한 `currentAlbum`을 스토어에 써넣으면, 같은 스토어를 구독하는 다른 컴포넌트를 렌더링 도중 갱신하게 되어 컴포넌트 렌더 순서에 의존하는 취약한 구조가 된다. 대신 `MusicPlayer`가 자체적으로 `useAlbumTracks`를 호출해 직접 계산하도록 분리했다. 같은 `queryKey`로 TanStack Query 캐시를 공유하므로 중복 네트워크 요청은 없다 |
| `useAlbumTracks` 호출 + 재생 가능 여부 판별 로직을 `PlayerPlayabilityCheck`(화면 없는 컴포넌트)로 분리 | `useQuery`(TanStack Query 훅)와 렌더 중 값 비교 패턴은 React 컴포넌트의 렌더링 사이클 안에서만 동작 가능해, 순수 JS 함수인 Zustand 스토어 안에는 넣을 수 없다 |
| `resolveTrackAvailability` 호출을 렌더 중이 아니라 `useEffect` 안에서 실행 | 렌더링 도중 스토어를 갱신하면 같은 스토어를 구독하는 다른 컴포넌트(`MusicPlayer` 등)를 렌더링 도중 갱신하게 된다. 커밋 이후(`useEffect`)로 미뤄 컴포넌트 렌더 순서 의존성을 없앴다 |
| `next`/`prev`가 `tracksLength`/`isTracksLoading`을 인자로 받음 | 이 값들은 `useAlbumTracks`(TanStack Query)에서만 얻을 수 있어 스토어 내부(`get()`)에서 직접 접근할 수 없다. 유일한 호출처인 `MusicPlayer`가 자신이 가진 값을 인자로 전달하도록 했다 |

---

## 구현 상세

### `stores/usePlayerStore.ts` (신규)
- `queue`, `currentAlbumId`, `currentTrackIndex`, `isPlaying`, `playbackError`, `isNavigating`, `handledKey` 상태
- `playQueue`, `syncQueue`, `togglePlay`, `closePlayer`, `next`, `prev`, `notifyPlaybackError`, `clearPlaybackError`, `resolveTrackAvailability` 액션
- `resolveTrackAvailability`는 `trackKey`(`{currentAlbumId}:{currentTrackIndex}`)와 `handledKey` 비교를 내부에서 자체 처리해, 호출하는 쪽은 매번 호출만 하면 되도록 설계

### `components/PlayerPlayabilityCheck.tsx` (신규)
- `usePlayerStore`로 `queue`/`currentAlbumId`/`currentTrackIndex` 구독 → `currentCollection` 도출 → `useAlbumTracks` 호출
- `useEffect(deps: [tracks, isTracksLoading, currentAlbumId, currentTrackIndex, resolveTrackAvailability])`로 `resolveTrackAvailability` 호출
- `return null` — 화면에 아무것도 그리지 않고 `App.tsx`에 `<RouterProvider>`와 형제로 마운트

### `components/MusicPlayer.tsx`
- `usePlayerStore` selector로 상태/액션 구독 + 자체 `useAlbumTracks` 호출로 `currentAlbum`을 `useMemo`로 계산
- `next`/`prev` 호출부에 `tracks.length`, `isTracksLoading` 전달

### `components/collection/AlbumCard.tsx`, `pages/MainPage.tsx`
- `usePlayerStore((state) => state.playQueue)` / `usePlayerStore((state) => state.syncQueue)`로 필요한 액션만 selector 구독

### 삭제
- `hooks/usePlayer.ts`, `components/PlayerProvider.tsx`

---

## 트러블슈팅

### 앨범 재생 버튼 클릭 시 "Too many re-renders" 무한 루프
- **문제**: 리팩토링 후 앨범 재생 버튼을 누르면 `Error: Too many re-renders` 발생
- **원인**: `MusicPlayer`가 `currentAlbum`을 매 렌더 새 객체 리터럴로 계산했는데, `if (currentAlbum !== trackedAlbum) { setTrackedAlbum(currentAlbum); ... }` 코드가 "새 앨범이 재생 시작됨"을 참조 비교로 판단하고 있었음. 재생 중 진행바 갱신(`handleTimeUpdate`)으로 `MusicPlayer`가 자기 자신을 리렌더링할 때마다 `currentAlbum`이 내용은 같아도 매번 다른 객체가 되어 `!==` 비교가 항상 참이 됨 → `setTrackedAlbum` → 리렌더 → 새 객체 → 다시 참 → ... 무한 루프. Context 시절엔 `currentAlbum`이 부모(`PlayerProvider`)가 실제로 리렌더링될 때만 새로 계산되어 이 문제가 없었음(참고: [이슈 #55 트러블슈팅](55-미니-플레이어-이전-다음-곡-이동-재생-큐)도 같은 유형의 원인)
- **해결**: `currentAlbum` 계산을 `useMemo(() => ..., [currentCollection, currentTrack, isTracksLoading])`로 감싸, 실제로 이 값들이 바뀔 때만 새 객체가 만들어지도록 수정

---

## 참고

- [이슈 #78](https://github.com/chldntjr1321/Dig-The-Crate/issues/78)
- [PR #79](https://github.com/chldntjr1321/Dig-The-Crate/pull/79)
- [이슈 #55 위키](55-미니-플레이어-이전-다음-곡-이동-재생-큐) — 참조 안정성 때문에 생긴 무한 리렌더를 다룬 유사 사례
