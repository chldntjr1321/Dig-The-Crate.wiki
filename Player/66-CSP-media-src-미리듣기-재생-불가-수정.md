## #66 - CSP media-src 누락으로 iTunes 미리듣기 재생 불가 수정

### 작업 요약

앨범 미리듣기 재생 시 플레이어 UI는 뜨지만 재생바가 움직이지 않고 소리가 나지 않던 버그를 수정했다. 원인은 `vercel.json`의 CSP에 `media-src` 지시어가 없어 iTunes 미리듣기 오디오 도메인이 차단되던 것.

---

### 기술적 결정

| 결정 | 이유 |
|------|------|
| `media-src`에 `audio-ssl.itunes.apple.com`만 추가 (와일드카드 미사용) | iTunes 검색 API로 실제 반환되는 `previewUrl`을 여러 검색어로 확인한 결과 도메인이 `audio-ssl.itunes.apple.com`으로 일관됨. 필요한 도메인만 최소한으로 허용 |

---

### 구현 상세

**`vercel.json`**
- CSP `media-src 'self' https://audio-ssl.itunes.apple.com;` 추가
- `connect-src`의 `https://itunes.apple.com`은 검색 API(fetch) 요청용이라 오디오 재생과는 무관하며, `media-src`를 별도로 추가해야 했음

---

### 트러블슈팅

**미리듣기 재생 시 재생바가 안 움직이고 소리도 안 남**
- 문제: 게스트 계정/일반 계정 모두, Vercel 배포 환경(Preview 확인)에서 재생 버튼을 눌러도 오디오가 재생되지 않음. 콘솔에 다음 에러 발생:
  ```
  Loading media from '<URL>' violates the following Content Security Policy directive: "default-src 'self'". Note that 'media-src' was not explicitly set, so 'default-src' is used as a fallback. The action has been blocked.
  ```
- 원인: `vercel.json`의 CSP에 `media-src` 지시어가 없어 `default-src 'self'`로 fallback됨. `MusicPlayer.tsx`의 `<audio src={currentAlbum.previewUrl}>`가 로드하는 iTunes 미리듣기 오디오 파일 도메인(`audio-ssl.itunes.apple.com`)이 허용 목록에 없어 브라우저가 차단
- 확인: CSP 헤더는 Vercel 배포 환경에만 적용되는 응답 헤더라, 로컬 `npm run dev`에서는 이 헤더 자체가 적용되지 않아 재현되지 않음. 미리듣기 재생 기능을 로컬 개발 서버로만 검증하고 실제 배포 환경에서 끝까지 테스트한 적이 없어 지금까지 발견되지 않았던 것으로 추정
- 해결: `media-src`에 `https://audio-ssl.itunes.apple.com` 추가
- 유사 전례: #59에서 `img-src`에 `wsrv.nl` 누락으로 프로덕션에서만 색상 추출용 이미지가 안 뜨던 것과 동일한 패턴 (CSP 설정은 로컬에서 검증 불가하다는 점 유의)

---

### 참고

- 관련 이슈: #66
