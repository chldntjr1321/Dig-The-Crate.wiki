## #5 - Supabase 인증 연동 (useAuth)

### 작업 요약

Supabase Auth를 연동해 로그인/회원가입/로그아웃 기능을 구현했다.
세션 만료 시 자동 로그아웃은 ProtectedRoute가 담당한다.

---

### 기술적 결정

| 결정 | 이유 |
|------|------|
| `useAuth`에서 `supabase.auth` 직접 호출 | Auth는 DB 쿼리가 아닌 세션 관리라 services/ 레이어가 실질적 이점 없음 |
| `services/auth.ts` 미생성 | services/의 역할(교체 비용 절감)이 인증에는 해당하지 않음. 아키텍처 규칙도 "DB 쿼리는 services/ 경유"로 범위를 좁혀 수정 |
| `ProtectedRoute`를 별도 파일로 분리 | router.tsx에 컴포넌트와 객체를 같이 두면 Vite Fast Refresh 경고 발생 |
| `useNavigate` 대신 `ProtectedRoute`로 리다이렉트 | useAuth는 상태 관리만 담당해야 함. 네비게이션 로직은 ProtectedRoute가 처리 |
| 이메일 인증 미사용 | 개인 웹앱 특성상 불필요. Supabase 대시보드에서 Confirm email 옵션 해제 |
| CSP 헤더 추가 (vercel.json) | Supabase 세션이 localStorage에 저장되어 XSS 공격에 노출될 수 있음. CSP로 외부 스크립트 실행 자체를 차단 |
| httpOnly 쿠키 미사용 | 서버가 없는 순수 SPA라 서버 응답 헤더로만 설정 가능한 httpOnly 쿠키를 사용할 수 없음 |

---

### 구현 상세

**`useAuth.ts`**
- `getSession()`으로 앱 첫 진입 시 세션 복원
- `onAuthStateChange`로 세션 변경 실시간 구독 (토큰 갱신, 로그아웃 등)
- `signUp` 시 닉네임을 `options.data.nickname`으로 전달 (Supabase user_metadata에 저장)
- 에러는 throw해서 호출부(Form)에서 처리

**`ProtectedRoute.tsx`**
- `loading` 중엔 `LoadingSpinner` 렌더링 (세션 확인 전 레이아웃 깜빡임 방지)
- `user`가 null이면 `<Navigate to="/login" />` (세션 만료 포함 자동 처리)
- 로그인 상태면 `<Outlet />`으로 자식 라우트 렌더링

**`LoginForm` / `SignupForm`**
- 모든 필드 채워야 버튼 활성화
- 비밀번호 불일치 시 서버 요청 없이 즉시 에러 표시
- 인증 성공 시 `/`로 리다이렉트
- Supabase 에러는 사용자 친화적 메시지로 변환

**`vercel.json` CSP**
- `script-src 'self'` — 외부 스크립트 차단 (XSS 핵심 방어)
- `connect-src` — Supabase REST + WebSocket, Discogs API, iTunes API 허용
- `img-src` — Discogs 이미지 도메인(`i.discogs.com`)만 허용

---

### 트러블슈팅

**`FormEvent` deprecated (React 19)**
- 문제: `import type { FormEvent } from 'react'` 사용 시 IDE에서 deprecated 경고
- 원인: React 19에서 `FormEvent`가 deprecated됨. 폼 제출엔 `SubmitEvent<HTMLFormElement>` 사용 권장
- 해결: `import { type SubmitEvent } from 'react'`로 교체. CLAUDE.md 코딩 컨벤션에 규칙 추가

**Fast Refresh 경고**
- 문제: `ProtectedRoute`를 `router.tsx` 안에 정의하면 Vite Fast Refresh 경고 발생
- 원인: 컴포넌트와 비컴포넌트(router 객체)를 같은 파일에서 export하면 Fast Refresh가 동작하지 않음
- 해결: `components/ProtectedRoute.tsx`로 분리. CLAUDE.md 규칙도 수정

---

### 참고

- [Supabase Auth 공식 문서](https://supabase.com/docs/guides/auth)
- [Content Security Policy MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
