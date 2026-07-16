# 44 - LP 플레이어 UI + 애니메이션 최적화 (Phase 2)

## 작업 요약

메인 페이지 앨범 카드에 hover 시 재생 버튼을 추가하고, 클릭하면 좌하단 미니 플레이어가 뜨면서 iTunes 미리듣기(30초)가 재생되도록 구현했다. 재생 상태는 React Context로 전역 관리하고, LP 회전 애니메이션은 JS `setInterval` 방식으로 먼저 구현해 성능을 측정한 뒤 CSS `animation` 방식으로 전환해 before/after를 비교했다.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| 전역 재생 상태를 Zustand 대신 React Context(`PlayerProvider`/`usePlayer`)로 구현 | `usePlayer()`를 구독하는 곳이 재생 버튼들 + `MusicPlayer` 정도로 적어서, Zustand의 핵심 이점(부분 구독으로 리렌더링 범위 축소)이 체감될 규모가 아님. 새 라이브러리 설치도 피할 수 있음 |
| `MusicPlayButton`을 `components/collection/`에 그대로 두고 `size`/`isPlaying`/`disabled` prop으로 확장해 `AlbumCardOverlay`와 `MusicPlayer` 양쪽에서 재사용 | 두 곳 다 아직 컬렉션(메인) 페이지 범위 안이라, `components/ui/`로 옮길 만큼 도메인이 갈리지 않음(검색 페이지처럼 실제로 다른 도메인에서 쓰일 때 이동하기로 함) |
| `AlbumCardOverlay`(dimmed + X버튼) / `AlbumInfo`(텍스트) / `MusicPlayButton`을 형제 관계로 재구성 | 처음엔 `MusicPlayButton`이 `AlbumInfo`의 자식이었는데, "정보 표시" 컴포넌트에 "액션(재생)" 컴포넌트가 자식으로 들어가는 게 의미상 어색해서 부모(`AlbumCardOverlay`)가 한 줄 배치를 담당하고 둘을 형제로 분리 |
| `PlayingAlbum`에 `previewUrl: string \| null`, `isPreviewLoading: boolean` 필드 포함 | 재생 버튼 클릭 시점엔 아직 iTunes 조회가 안 끝났으므로, 일단 `previewUrl: null`로 미니 플레이어부터 띄우고 조회가 끝나면 다시 `play()`를 호출해 채워 넣는 2단계 흐름을 위해 상태 자체에 로딩 여부를 포함시킴 |
| 미니 플레이어 닫힘 처리를 `setTimeout` 대신 `onAnimationEnd`로 구현 | 처음엔 CSS `0.3s`와 JS `setTimeout(..., 300)` 두 곳에 같은 시간 값이 중복돼 있었음. `animationend` 이벤트로 "애니메이션이 실제로 끝난 시점"을 감지하도록 바꿔서 값 중복과 어긋날 위험을 제거 |
| 마지막 줄 앨범이 미니 플레이어에 가려지는 문제를, 그리드 하단 padding이나 spacer 대신 "스크롤 시 플레이어를 재생 유지한 채 슬라이드다운으로 숨기기"로 해결 | padding 방식은 스크롤 다 내려도 빈 공간이 항상 남아 어색했음. `isClosing`(X버튼로 닫음)과 `hiddenByScroll`(스크롤로 숨김)을 분리해서, 스크롤 숨김은 `closePlayer()`를 호출하지 않고 CSS 클래스만 바꿔 재생을 유지한 채 시각적으로만 사라지게 함 |
| 스크롤 위치 감지를 `IntersectionObserver` + `rootMargin` 대신 `scrollHeight - scrollTop - clientHeight` 직접 계산으로 구현 | `rootMargin`을 음수로 줘서 "바닥에서 N px 남았을 때" 감지하려 했는데, 실제 sentinel 아래 여백이 그 값보다 작아서 조건을 영영 못 넘는 버그가 있었음. 스크롤 위치를 직접 계산하는 방식은 주변 요소의 padding 값과 결합되지 않아 더 안정적 |
| 에러 토스트를 `MusicPlayer` 전용으로 새로 만들지 않고 기존 `Toast` 컴포넌트에 `position: 'fixed' \| 'anchored'` prop을 추가해 재사용 | `anchored`는 `absolute bottom-full`로 부모(플레이어의 `fixed` 박스) 바로 위에 붙는 방식이라, 화면 좌표를 계산할 필요 없이 플레이어를 따라다님. 기존 `Toast`의 페이드인/아웃 로직을 그대로 재사용해 중복 구현을 피함 |
| LP 회전 애니메이션을 JS `setInterval` 방식으로 먼저 구현한 뒤 CSS `animation`으로 전환 | 이슈에 명시된 학습 목적(메인 스레드 점유 JS vs 컴포지터 처리 CSS)에 따라 의도적으로 "나쁜 방식"을 먼저 구현해 DevTools Performance로 실측 비교 |
| "이전 곡" 버튼을 실제 이전 트랙 이동이 아니라 "현재 트랙 처음(0:00)으로 되돌리기"로 구현 | 재생 큐/인덱스 개념이 없어 실제 이전 곡 이동이 불가능함. 진짜 이전/다음 곡 이동은 별도 이슈(#55)로 분리 |

---

## 구현 상세

### `components/collection/MusicPlayButton.tsx`
- `size`(`sm`/`md`), `onClick`, `disabled`, `isPlaying` prop을 받는 공용 재생 버튼
- `isPlaying`에 따라 재생▶ / 일시정지⏸ 아이콘 전환

### `components/collection/AlbumCardOverlay.tsx` / `AlbumInfo.tsx`
- 호버 시 dimmed 배경 + X버튼(상단) + `AlbumInfo`(텍스트) + `MusicPlayButton`(하단, 형제 관계)

### `hooks/usePlayer.ts` + `components/PlayerProvider.tsx`
- `PlayerContext`: `currentAlbum`, `isPlaying`, `play`, `togglePlay`, `closePlayer`, `playbackError`, `notifyPlaybackError`, `clearPlaybackError`
- React 19 문법으로 `<PlayerContext.Provider>` 대신 `<PlayerContext value={...}>` 사용
- `App.tsx`에서 `QueryClientProvider` 안쪽, 라우터 전체를 감싸는 위치에 배치

### `services/itunes.ts` / `hooks/useAlbumPreview.ts`
- `getPreviewUrl(artistName, albumName)`: iTunes `entity=musicTrack&limit=1`로 검색해 `previewUrl` 반환. 매칭 실패/네트워크 에러 모두 `null`로 통일
- `useAlbumPreview`: `useReleaseDetail`과 동일한 패턴의 TanStack Query 래퍼

### `components/collection/AlbumCard.tsx`
- 재생 버튼 클릭 → `play()`로 즉시 미니 플레이어 노출(`previewUrl: null` 또는 캐시된 값) → `useAlbumPreview` 조회 완료 시 `play()` 재호출로 실제 결과 반영
- 조회 실패 시 `notifyPlaybackError('재생할 수 없습니다.')`

### `components/MusicPlayer.tsx`
- `usePlayer()`로 `currentAlbum` 구독, 없으면 `null` 렌더링(마운트 안 함)
- `<audio>` + `audioRef`로 실제 재생/일시정지/진행바(`onTimeUpdate`)/종료 처리(`onEnded`) 구현
- LP 회전: `.lp-spin`(CSS `animation`) 클래스 + `animationPlayState`(`running`/`paused`)로 토글 — JS 상태 없이 브라우저가 처리
- 등장/닫힘: `.player-enter`/`.player-exit`(CSS `animation`), 닫힘은 `onAnimationEnd`에서 `isClosing`(X버튼)일 때만 `closePlayer()` 호출
- 로딩 중: 커버 위 `skeleton-shimmer` 오버레이 + 제목 자리 `SkeletonBox`

### `pages/MainPage.tsx`
- `scroll` 이벤트로 `<main>`의 바닥까지 남은 거리를 계산해 `isNearBottom` 판단, `MusicPlayer`에 `hiddenByScroll`로 전달

---

## 트러블슈팅

### 재생할 앨범을 바꾸면 previewUrl이 null로 되돌아가는 문제
- **문제**: 앨범 A의 previewUrl 조회가 끝난 뒤, 다른 앨범을 재생했다가 A를 다시 클릭하면 previewUrl이 `null`로 초기화됨
- **원인**: 재클릭 시 무조건 `previewUrl: null`로 `play()`를 호출했는데, 이미 캐싱된 상태라 `useEffect`의 의존성(`previewUrl`, `isPreviewLoading`)이 변하지 않아 실제 값으로 갱신하는 로직이 재실행되지 않음
- **해결**: 재클릭 시 `isPreviewEnabled`가 이미 `true`면 캐시된 `previewUrl`을 즉시 재사용하도록 분기 추가

### 매칭 실패 앨범으로 전환 시 이전 오디오가 계속 재생되는 문제
- **문제**: 재생 중인 앨범에서 미리듣기가 없는 앨범으로 바꾸면, 소리는 이전 앨범 것이 계속 나오는데 재생/일시정지 버튼은 비활성화됨
- **원인**: `<audio>` 동기화 `useEffect`가 `previewUrl`이 없으면 아무 처리 없이 그냥 `return`해서, `audio.pause()`가 한 번도 호출되지 않음
- **해결**: `previewUrl`이 없는 경우를 명시적으로 분기해 `audio.pause()`를 먼저 호출하도록 수정

### 미리듣기 재생이 끝난 뒤 다시 재생이 안 되는 문제
- **문제**: 30초 미리듣기가 끝나고 재생 버튼을 다시 눌러도 소리가 안 남
- **원인**: `onEnded`에서 `togglePlay()`만 호출하고 `audio.currentTime`을 리셋하지 않아, 트랙이 이미 끝(`duration`)에 있는 상태로 남음
- **해결**: `onEnded`에서 `currentTime = 0`으로 되돌린 뒤 `togglePlay()` 호출

### 스크롤 숨김 감지(`IntersectionObserver`)가 동작하지 않는 문제
- **문제**: 마지막 줄까지 스크롤해도 미니 플레이어가 숨겨지지 않음
- **원인**: `rootMargin: '0px 0px -120px 0px'`로 "바닥에서 120px 남았을 때" 감지하려 했는데, sentinel 아래 실제 여백(`p-8` + `pb-12` ≈ 80px)이 120px보다 작아 조건을 영영 넘지 못함. 부수적으로 sentinel의 높이가 0이라 교차 영역이 0/0으로 계산되는 문제도 있었음
- **해결**: `IntersectionObserver` 방식을 버리고, `<main>`의 `scrollHeight - scrollTop - clientHeight`를 `scroll` 이벤트마다 직접 계산하는 방식으로 교체. 패딩 값에 의존하지 않아 더 안정적

### 최신 `eslint-plugin-react-hooks`(v7, React Compiler 규칙)와의 충돌
- **문제**: `useEffect` 안에서 직접 `setState`를 호출하거나, 렌더링 중 `ref.current`를 읽고 쓰면 lint 에러 발생
- **원인**: v7부터 "렌더는 순수해야 한다"는 규칙이 강화되어 `useEffect` body에서의 동기 `setState`와 렌더 중 ref 접근을 모두 금지함
- **해결**: "prop이 바뀔 때 state를 리셋"하는 경우는 React 공식 권장 패턴(렌더링 중 조건부로 이전 값과 비교해 `setState`)으로 처리하고, 타이머 정리처럼 진짜 부수효과가 필요한 경우만 `useEffect`에 남김. `Toast.tsx`의 기존 `requestAnimationFrame` 패턴도 동일한 이유로 재사용

---

## 성능 비교: LP 회전 애니메이션 (JS `setInterval` → CSS `animation`)

| 항목 | JS 방식 (before) | CSS 방식 (after) |
|------|------|------|
| 구현 | `setInterval(50ms)` + `useState` + 리액트 리렌더링 | `@keyframes` + `animation-play-state` 토글 |
| 처리 스레드 | 메인 스레드 (JS 실행 + 리액트 커밋) | 컴포지터 스레드 (GPU) |
| 스크립트 시간 (제한 없음) | 756ms / 19,535ms (3.9%) | 126ms / 15,541ms (0.8%) |
| 스크립트 시간 (CPU 4x throttle) | 2,782ms / 19,818ms (**14.0%**) | 511ms / 15,986ms (**3.2%**) |
| 렌더링 (CPU 4x) | 488ms | 111ms |
| 페인팅 (CPU 4x) | 81ms | 30ms |

CPU 성능이 낮은 환경(4x throttle)일수록 두 방식의 차이가 뚜렷했다. JS 방식은 스크립트 실행이 전체 녹화 시간의 14%를 차지한 반면 CSS 방식은 3.2%에 그쳐, 약 4.4배의 메인 스레드 부담 차이가 실측으로 확인됐다. DevTools 타임라인상으로도 JS 방식은 `Scheduler`/`Components` 줄에 리액트 리렌더링이 촘촘히 찍힌 반면, CSS 방식은 해당 줄이 거의 비어있고 `GPU` 줄만 지속적으로 활동했다.

---

## 참고

- iTunes Search API는 앨범이 아닌 트랙 단위로 매칭되고(`entity=musicTrack&limit=1`), 특정 곡을 콕 집어 지정할 방법이 없다. "앨범 재생"이라고 되어 있지만 실제로는 iTunes가 찾아낸 대표곡 한 곡의 30초 하이라이트만 재생된다.
- `previewUrl`은 DB에 저장하지 않는다. iTunes API가 무료/무제한(명시적 rate limit 없음)이라 매번 재조회해도 비용이 낮고, DB 스키마 변경 부담을 감수할 만큼의 이득이 없다고 판단했다.
- 실제 이전/다음 곡 이동(재생 큐 필요)은 [이슈 #55](https://github.com/chldntjr1321/Dig-The-Crate/issues/55)로 분리했다.
- 검색어를 URL 쿼리에 반영하는 아이디어(`useSearchParams`)는 이번 작업 중 논의됐으나 범위 밖이라 [이슈 #54](https://github.com/chldntjr1321/Dig-The-Crate/issues/54)로 분리했다.
