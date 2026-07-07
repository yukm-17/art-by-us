---
description: Serve the ART BY US static site locally so HTML includes (header/footer/modals) render.
---

이 사이트는 공통 조각을 jQuery `.load()`로 주입하는 HTML include를 쓴다. 파일을 `file://`로 직접 열면 브라우저 CORS 정책 때문에 헤더·푸터·모달이 로드되지 않으므로 **반드시 로컬 HTTP 서버**로 미리봐야 한다.

## 실행

리포지토리 루트에서:

```bash
python3 -m http.server 8000
```

그다음 브라우저에서 열기:
- 홈: http://localhost:8000/index.html
- 사용자 서브 예시: http://localhost:8000/sub/studio.html
- 회원 예시: http://localhost:8000/member/cart.html
- 호스트 예시: http://localhost:8000/host/audition_list.html
- 관리자 예시: http://localhost:8000/admin/index.html

`python3`가 없으면 대안:
```bash
npx --yes serve -l 8000 .
```

## 확인 포인트
- 상단 헤더/네비, 하단 푸터, `#modals`가 실제로 채워지는지 (빈 채로 남아 있으면 include 로더 스크립트나 상대경로가 틀린 것).
- 개발자도구 콘솔/네트워크 탭에서 `include/**` 요청이 404가 아닌지.

$ARGUMENTS
