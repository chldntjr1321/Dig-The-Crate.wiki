# 29 - MainPage 목업 폴백 및 스크롤 버그 수정

## 작업 요약

이슈 #8 검증 중 발견한 두 가지 `MainPage` 버그를 수정했다. 컬렉션이 0개일 때 목업 데이터로 폴백되어 빈 상태 UI가 안 뜨던 문제, 그리고 앨범 개수와 무관하게 항상 스크롤이 생기던 계산값 문제.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| `MOCK_COLLECTIONS` 상수 및 폴백 로직(`realCollections.length > 0 ? realCollections : MOCK_COLLECTIONS`) 완전 제거 | 이슈 #7 커밋에서 "목업 데이터 제거"가 명시적으로 이뤄졌었는데, 이슈 #9(검색 페이지 UI) 커밋에 검색 페이지 테스트용으로 다시 섞여 들어와 정리가 안 된 채 남아있었음. `collections.length === 0` 분기(`EmptyCollection`)가 도달 불가능한 죽은 코드가 되는 부작용이 있어 원래 의도(실데이터 기준)대로 되돌림 |
| `min-h-[calc(100vh-8rem)]` → `min-h-[calc(100vh-9rem)]` | 헤더 높이(4rem, `mt-16`) + 컬렉션 영역 상하 패딩(`pt-8` 2rem + `pb-12` 3rem = 5rem)을 합치면 총 9rem을 빼야 정확한데 8rem만 빼고 있어서, 콘텐츠 최소 높이가 스크롤 컨테이너 높이보다 1rem(16px) 항상 크게 계산됨 → 앨범이 1개뿐이어도 스크롤바가 생기는 원인이었음 |
| 근본적인 `Header`의 `fixed` 포지션 구조 리팩토링(sticky 전환, flex 기반 레이아웃)은 이번 이슈에서 다루지 않음 | `Header`가 `MainPage`/`SearchPage` 공용 컴포넌트라 `SearchPage`까지 함께 손대야 하는 더 큰 작업이라 스코프 초과로 판단, 이슈 #31로 분리 |

---

## 구현 상세

### 목업 폴백 제거

```diff
- const { collections: realCollections, isLoading } = useCollections(sortBy)
- const collections = realCollections.length > 0 ? realCollections : MOCK_COLLECTIONS
+ const { collections, isLoading } = useCollections(sortBy)
```

`MOCK_COLLECTIONS` 배열과 관련 `Collection` 타입 import도 함께 제거.

### 스크롤 계산값 수정

```
main:  h-[calc(100vh-4rem)]                 ← 헤더(4rem) 뺀 스크롤 컨테이너
 └ div: pt-8(2rem) + pb-12(3rem)
     └ bg-wall: min-h-[calc(100vh-9rem)]    ← 4rem + 2rem + 3rem = 9rem
```

컨테이너 높이(`100vh - 4rem`)와 콘텐츠 최소 높이(패딩 포함, `100vh - 9rem` + 5rem = `100vh - 4rem`)가 정확히 일치하도록 맞춰서, 그리드 콘텐츠가 실제로 넘칠 때만 스크롤이 생기도록 함.

---

## 참고

- 계산값에 의존하지 않는 근본적인 레이아웃 구조 개선(Header sticky 전환 + flex 기반 레이아웃, 헤더 UI 개선 포함)은 [이슈 #31](https://github.com/chldntjr1321/Dig-The-Crate/issues/31)로 분리 등록함
