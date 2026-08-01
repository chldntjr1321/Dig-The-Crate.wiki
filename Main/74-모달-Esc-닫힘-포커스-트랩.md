# 74 - 모달 Esc 닫힘 및 포커스 트랩 미적용

## 작업 요약

세부 모달(`AlbumDetailModal`)과 삭제 확인 모달(`DeleteConfirmModal`) 모두 `Esc` 닫힘과 키보드 포커스 트랩이 없던 문제를 공용 훅 `useFocusTrap`으로 해결했다. 앨범 카드의 호버 전용 오버레이가 키보드 포커스 시엔 안 보이던 접근성 문제도 함께 수정했다.

---

## 기술적 결정

| 결정 | 이유 |
|------|------|
| 포커스 트랩 로직을 `useFocusTrap` 훅으로 공용화 | `ui/Modal.tsx`(공용, `DeleteConfirmModal`이 사용)와 `AlbumDetailModal`(자체 구현) 두 컴포넌트가 마크업 구조는 다르지만 필요한 로직(초기 포커스 이동, `Esc` 닫힘, `Tab` 트랩, 닫힐 때 포커스 복원)은 완전히 동일했다. 각 컴포넌트에 중복 구현하는 대신 `containerRef`와 `onClose` 콜백만 받는 훅으로 뽑아냈다 |
| 초기 포커스를 첫 번째 포커스 가능 요소가 아니라 패널 컨테이너(`tabIndex={-1}`) 자체로 고정 | 처음엔 `focusables[0]`(대부분 닫기 버튼)으로 포커스를 줬는데, 두 가지 문제가 있었다. (1) 닫기 버튼이 열리자마자 포커스 대상이 되면 사용자가 실수로 `Enter`/`Space`를 눌러 즉시 닫힐 위험이 있음. (2) 스크립트로 준 포커스는 브라우저가 포커스 링을 바로 안 보여주고 첫 키보드 입력 시점에야 보여줘서, `Esc`를 누르는 순간 마치 그때 닫기 버튼으로 포커스가 이동한 것처럼 보이는 혼란이 있었다. 패널 컨테이너로 초기 포커스를 고정해 두 문제를 모두 해소했다 |
| `AlbumDetailModal`은 `useFocusTrap`에 원래 `onClose` prop이 아니라 로컬 `handleClose`를 넘김 | `handleClose`는 페이드아웃 애니메이션 후 400ms 뒤에 `onClose`를 호출하는 함수. 배경 클릭/X 버튼 클릭도 전부 이 함수를 거치므로, `Esc`도 동일한 함수를 타야 닫는 방식에 상관없이 항상 같은 애니메이션이 보장됨 |
| `AlbumCardOverlay`에 `group-focus-within:opacity-100` 추가 | 삭제/재생 버튼이 `group-hover:opacity-100`으로만 노출되고 있어서, `Tab`으로 그 버튼들에 포커스가 가도 화면엔 아무것도 안 보이는 상태로 조작하게 되는 문제가 있었다. `:focus-within`(자식 중 하나라도 포커스를 가지면 매치)을 추가해 마우스 호버와 동일하게 노출되도록 함 |

---

## 구현 상세

### `hooks/useFocusTrap.ts` (신규)
- `containerRef`(모달 패널 엘리먼트), `onClose` 콜백을 받음
- 마운트 시 `container.focus()`로 초기 포커스 고정
- `Esc` → `onClose()` 호출
- `Tab`/`Shift+Tab`: 컨테이너 안 첫/마지막 포커스 가능 요소에서 순환 (경계에서 `e.preventDefault()` 후 반대쪽으로 이동)
- 언마운트 시 모달 열리기 전 포커스였던 엘리먼트로 복원
- `document`에 `keydown` 리스너를 등록하지만, `useEffect`의 마운트/언마운트 생명주기에 묶여 있어 모달이 열려있는 동안만 유효함

### `components/ui/Modal.tsx`
- `panelRef` 추가, `useFocusTrap(panelRef, onClose)` 연결, 패널에 `tabIndex={-1}`

### `components/AlbumDetailModal.tsx`
- `panelRef` 추가, `useFocusTrap(panelRef, handleClose)` 연결, 패널에 `tabIndex={-1}`

### `components/collection/AlbumCardOverlay.tsx`
- 오버레이 `<div>`에 `group-focus-within:opacity-100` 추가

---

## 참고

- [이슈 #74](https://github.com/chldntjr1321/Dig-The-Crate/issues/74)
- [이슈 #50 위키](50-메인-페이지-앨범-클릭-상세-모달-추가) — 이번에 손본 `AlbumDetailModal`의 최초 도입
