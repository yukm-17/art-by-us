---
name: new-page
description: Scaffold a new HTML page for the ART BY US static site so it matches the project's include system, relative-path depth, and area conventions. Use when the user asks to create/add a new page, screen, or route in this repo (user/sub/member/host/admin areas) — e.g. "새 페이지 만들어줘", "add a studio detail page", "make a new host list page".
---

# 새 페이지 스캐폴딩 (ART BY US)

이 사이트는 빌드 시스템이 없고 공통 조각을 HTML include(`.load()`)로 주입한다. 새 페이지는 **영역마다 로더 스크립트·상대경로 깊이·CSS가 다르다.** 아래 절차로 실수를 막는다.

## 절차

### 1. 영역 결정
어느 디렉토리에 놓을지 먼저 정한다.

| 영역 | 위치 | 성격 |
|------|------|------|
| 사용자 서브 | `sub/` | 카테고리/상세/검색 등 공개 페이지 |
| 사용자 회원 | `member/` | 로그인 사용자(장바구니·예약·채팅·회원) |
| 호스트 | `host/` | 판매자 등록/리스트/정산 |
| 관리자 | `admin/` | 운영자 관리 |
| 루트 | `/` | 진입점(드묾, 보통 기존 페이지 수정) |

### 2. 형제 파일을 기준으로 복사
**새 boilerplate를 지어내지 말 것.** 같은 디렉토리의 가장 비슷한 기존 페이지를 골라 복제한 뒤 내용만 바꾼다. 이것이 상대경로·include·CSS 링크를 맞추는 가장 안전한 방법이다.

- `sub/` 새 상세 페이지 → `sub/studio_view.html` 등 기존 `*_view.html` 기준
- `sub/` 새 검색 페이지 → `sub/studio_search.html` 기준
- `member/` → 가장 가까운 `member/*.html` 기준
- `host/` → 가장 가까운 `host/*.html` 기준
- `admin/` → 가장 가까운 `admin/*.html` 기준 (경로가 `../../`인 점 유지)

### 3. 필수 뼈대 확인
어느 영역이든 페이지는 다음을 지킨다:
- `<!DOCTYPE html>` + `<html lang="ko">` + `<title>ART BY US</title>`
- Bootstrap CSS는 CDN(기존 페이지와 동일한 버전/무결성 해시), custom CSS는 영역에 맞는 상대경로
- 공통 조각은 직접 넣지 말고 **빈 컨테이너**만 둔다: `<header id="header"></header>`, `<div id="modals"></div>`, `<footer id="footer"></footer>` (해당 페이지가 쓰는 것만)
- 문서 하단 스크립트 순서: jQuery → popper → bootstrap → (필요한 벤더 JS) → 영역 로더 스크립트

### 4. 영역별 로더 스크립트 (틀리기 쉬운 부분)

| 영역 | 로더 `<script>` | 주입되는 헤더 파셜 |
|------|-----------------|--------------------|
| `sub/`, `member/` | `../js/include_html.js` | `../include/common/header_sub.html` |
| `host/` | `../js/include_html_host.js` (+ `../css/custom_host.css`) | `../include/common/header_host_sub.html` |
| `admin/` | `../../js/include_html_admin.js` | `../../include/admin/sidebar.html` |
| 루트 | 인라인 `$('#header').load('include/common/header.html')` | 접두사 없는 `include/...` |

- 사용자 서브 페이지에서 검색영역/리스트가 필요하면 `#pageNav`에 적절한 클래스(`type-a/b/c`, `page-studio|class|performance|audition|store`)를 부여한다. 로더가 이 클래스를 보고 알맞은 파셜을 주입한다 (`js/include_html.js` 참고).

### 5. 검증
- 새 파일에서 참조하는 모든 상대경로(`../css`, `../js`, `../include`, `../img`)가 실제로 존재하는지 확인.
- `/preview`로 로컬 서버를 띄워 헤더·푸터·모달이 실제로 주입되는지 눈으로 확인한다 (`file://` 직접 열기는 CORS로 실패하니 금지).

## 하지 말 것
- 상대경로 깊이를 추측하기 (형제 파일에서 복사).
- CDN 버전/무결성 해시를 이 페이지만 임의로 변경하기.
- `*_bak.html`을 템플릿으로 쓰기 (gitignore된 백업본).
