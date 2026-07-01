# 10 - Discogs 검색 기능 연동

## 작업 요약

검색 페이지(#9)의 목업 데이터를 Discogs API 실데이터로 교체했다. 검색, 장르별 추천, 앨범 상세(tracklist) 조회를 각각 서비스/훅으로 분리하고, 실제 API를 붙이는 과정에서 드러난 장르 매핑 오류와 추천 결과 고정 문제를 함께 해결했다.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| `useDiscogsSearch`에 debounce 미적용 | 처음엔 이슈 스펙대로 debounce를 넣었으나, `SearchInput`이 Enter/버튼 클릭 시에만 `onSearch`를 호출하는 구조라 타이핑마다 검색이 나가지 않음. 이미 "확정된 시점"에만 검색어가 바뀌므로 debounce가 실질적으로 무의미해 제거 |
| 에러 메시지 fallback 문구를 `DiscogsNetworkError`와 다르게 분리 | 초기엔 `DiscogsNetworkError`와 미확인 에러의 fallback 문구가 우연히 같아 `instanceof` 분기가 죽은 코드처럼 보였음. fallback을 `'알 수 없는 오류가 발생했어요'`로 분리해 "아는 에러 vs 모르는 에러" 구분이 실제로 의미를 가지도록 함 |
| `CloseIcon`, `TrackList` 컴포넌트 분리 | `CloseIcon`은 `SearchInput`/`SearchResultCard`에서 동일 SVG가 실제로 중복되어 추출. `TrackList`는 중복은 없지만 로딩/빈 상태/목록 3갈래 분기가 있는 완결된 단위라 `SearchResultCard`의 책임(모달 열고닫기)을 가볍게 하기 위해 분리 |
| 로딩 텍스트 한 줄은 컴포넌트로 안 뺌 | 재사용처가 없는 단순 텍스트라 컴포넌트화해도 파일만 늘어남. 기존 `LoadingSpinner`는 풀페이지 전용이라 스타일도 안 맞아 무리하게 재사용하지 않음 |
| RECOMMEND 섹션 그리드를 `sm:grid-cols-3` 제외하고 `sm:grid-cols-4`로 | 추천은 정확히 4개 고정인데 3열 브레이크포인트를 거치면 태블릿에서 3+1로 어중간하게 줄바꿈됨. 개수가 가변적인 검색 결과 그리드는 3열을 유지하고, 추천 섹션만 분리 |
| GENRES의 `'R&B'`를 `'Funk / Soul'`로 직접 변경 (매핑 테이블 없이) | 실제 API 호출 결과 Discogs는 `genre=R&B` 요청에 결과 0개를 반환함 (Discogs는 이 장르를 `Funk / Soul`로 분류). 처음엔 UI 라벨(`R&B`)과 API 값(`Funk / Soul`)을 분리하는 `DISCOGS_GENRE_MAP`을 만들었으나, 매핑을 유지할 이유가 없어 API가 실제로 쓰는 값을 그대로 탭 라벨로 사용하는 쪽으로 단순화 |
| 추천 앨범을 `per_page=50` 후보 중 랜덤 1개로 선택 | `per_page=1`로 요청하면 Discogs가 정렬 기준 없이 항상 같은 1위 결과만 반환해, 같은 장르는 매번 같은 앨범이 고정으로 나오는 문제가 있었음. 실측 결과 `per_page`를 20→50→100으로 늘려도 응답 시간이 0.29초→0.35초→0.40초로 완만하게 늘어나는 수준이라, 4개 장르를 병렬 호출하는 구조에서는 50개로 늘려도 체감 차이가 거의 없다고 판단 |
| 백스페이스로 검색어를 비워도 즉시 `onSearch('')` 호출 | X 버튼은 클릭 시 바로 추천 화면으로 돌아가지만, 백스페이스로 지우면 `onChange`만 타서 Enter를 눌러야 반영되던 불일치가 있었음. 입력값이 빈 문자열이 되는 시점을 감지해 X 버튼과 동일하게 동작하도록 통일 |
| `getReleaseDetail`을 모달 열릴 때만 호출 (`useReleaseDetail`) | 검색/추천 결과에는 tracklist가 없고 `/releases/{id}` 별도 호출이 필요함. 검색 결과 전체에 대해 미리 호출하면 낭비이므로, `enabled: isOpen`으로 모달을 연 시점에만 지연 로딩 |

---

## 구현 상세

### 레이어 구조

```
SearchPage
  → useDiscogsSearch(query)     → searchAlbums(query)       — 검색어 확정 시 검색
  → useRecommendations()        → searchByGenre(genre, 50)  — 장르 6개 중 4개 랜덤, 각 50개 후보 중 1개 랜덤
  → SearchResultCard
      → useReleaseDetail(id, isOpen) → getReleaseDetail(id) — 모달 열릴 때만 tracklist 조회
```

### useRecommendations 추천 로직

1. 전체 6개 장르 중 4개를 랜덤으로 선택 (`pickRandomGenres`)
2. 선택된 4개 장르에 대해 `searchByGenre(genre, 50)`을 `Promise.all`로 병렬 호출 — Discogs가 이미 장르로 필터링한 50개 후보를 반환
3. 장르별 50개 후보 중 1개씩 랜덤 추출 (`pickRandomItem`)
4. 혹시 결과가 0개인 장르가 있으면 `undefined`를 필터링해 제외

### 에러 처리

| 상황 | 처리 |
|------|------|
| Discogs 429 | `'잠시 후 다시 시도해주세요'` |
| Discogs 네트워크 에러 | `'검색 중 문제가 발생했어요'` |
| 그 외 미확인 에러 | `'알 수 없는 오류가 발생했어요'` |

---

## 트러블슈팅

### 추천 앨범 개수가 3개/4개로 오락가락하고, 같은 앨범이 자주 반복됨

- **문제**: 추천 섹션에 앨범이 4개가 아니라 3개만 뜨는 경우가 있었고, 새로고침해도 매번 비슷한 앨범만 보임
- **원인 1**: `GENRES`의 `'R&B'`가 Discogs 실제 genre facet 값이 아니어서, 랜덤으로 고른 4개 장르에 R&B가 포함되면 그 자리는 결과 0개 → 3개로 보임. 실제 API 호출로 확인 (`R&B` → 0개, `Funk / Soul` → 131만여 개)
- **원인 2**: `per_page=1`로 요청하면 Discogs가 정렬 기준 없이 항상 같은 1위 결과를 반환 (`Jazz`로 3번 연속 호출해도 매번 동일한 `Lee Morgan - The Sidewinder`가 나옴을 확인). 후보 풀 자체는 넓은데(`per_page=20`에서 서로 다른 20개 확인) 항상 그 중 1개 고정 위치만 요청한 게 원인
- **해결**: `GENRES`를 Discogs 실제 값(`Funk / Soul`)으로 맞추고, `per_page`를 50으로 늘려 후보군 중 랜덤 1개를 뽑도록 변경

### `SearchResultCard.tsx` 포맷팅 이슈

- **문제**: `prettier --check`가 기존 파일에서 계속 실패
- **원인**: 이 프로젝트가 ESLint/Prettier 역할을 분리해뒀는데(ESLint는 포맷 검사 안 함), 지금까지 `prettier --write`를 전체 실행한 적이 없어 초기 커밋부터 줄 길이 등 포맷 이슈가 누적되어 있었음
- **해결**: 이번 작업에서 직접 건드린 파일만 포맷을 맞추고, 무관한 기존 코드까지 재포맷해 diff를 불필요하게 키우지 않도록 함
