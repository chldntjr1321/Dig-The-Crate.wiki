# 31 - Header sticky 전환 및 UI 개선

## 작업 요약

이슈 #29 작업 중 발견한 구조적 문제(`Header`가 `fixed`라 페이지마다 vh 기반 수동 계산이 필요했던 것)를 해결하고, 겸사겸사 헤더 UI도 정리했다. `Header`를 `sticky`로 바꾸고 `MainPage`/`SearchPage`를 flex 기반 레이아웃으로 전환했으며, 텍스트 네비게이션을 없애고 돋보기 아이콘이 검색 페이지로 바로 이동하도록 바꿨다.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| `Header`: `fixed` → `sticky top-0` | `fixed`는 문서 흐름(flow)에서 완전히 빠지기 때문에, 페이지마다 `mt-16`, `h-[calc(100vh-4rem)]` 같은 수동 계산이 필요했음. 이슈 #29에서 이 계산값이 어긋나 스크롤 버그가 발생했던 근본 원인. `sticky`는 flow 안에 남아있으면서 스크롤 시 상단에 붙는 동작을 하므로, 각 페이지 내부에서 `main`만 스크롤(`overflow-y-auto`)하는 이 프로젝트 구조에서는 `fixed`와 시각적으로 동일하게 동작하면서도 flow 안에 있어 계산이 필요 없어짐 |
| `MainPage`/`SearchPage`: `flex flex-col h-screen` + `main flex-1` + 내부 박스 `min-h-full` | `Header`가 flow에 들어오면서, `main`이 차지할 남은 공간을 vh 계산 없이 flexbox가 자동으로 분배하도록 함. 헤더 높이나 패딩이 바뀌어도 다시 계산할 필요가 없어짐 |
| 헤더의 `Collection`/`Search` 텍스트 네비게이션(`nav`) 제거 | 돋보기 아이콘이 검색 페이지 이동 역할을 대신하고, 로고 클릭이 이미 컬렉션(홈) 이동 역할을 하고 있어 텍스트 메뉴가 중복이었음 |
| 돋보기 아이콘: `button`(빈 `onClick`, 검색 모달 예정 TODO) → `NavLink to="/search"`, `isActive` 스타일 미적용 | 원래 검색 모달/인풋을 열 용도로 남겨둔 TODO였으나, 요구사항이 "그냥 검색 페이지로 이동"으로 확정되어 `NavLink`로 단순화. 활성 상태 강조도 필요 없다고 판단해 스타일 분기 제거 |
| 헤더 좌우 패딩: `px-32`(고정) → `px-4 md:px-16` | 화면 폭이 좁아져도 좌우 패딩이 8rem 그대로라 로고 왼쪽 여백이 과도하게 남는 문제 발견. 처음엔 `px-4 md:px-8 lg:px-16` 3단계로 시도했으나, 태블릿에서도 데스크톱과 동일한 패딩을 유지하고 싶다는 피드백에 따라 2단계로 정리 |
| 우측 아이콘(돋보기/로그아웃) 간격: `gap-4` → `gap-6` | 시각적으로 더 여유 있게 보이도록 조정 |

---

## 구현 상세

### 레이아웃 구조 (변경 후)

```
MainPage / SearchPage
  div (flex flex-col h-screen)
    Header (sticky top-0)
    main (flex-1, overflow-y-auto)
      ...컨텐츠 (필요 시 h-full / min-h-full로 부모 높이 상속)
```

vh 기반 `calc()` 값이 두 페이지 모두에서 사라졌다.

---

## 참고

- 이슈 #29 작업 중 발견되어 분리된 이슈
