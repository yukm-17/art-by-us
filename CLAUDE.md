# ART BY US — 프로젝트 가이드

한국어 예술 플랫폼(스튜디오·클래스·퍼포먼스·오디션·스토어) 정적 웹사이트. GitHub Pages로 호스팅되는 순수 HTML/CSS/JS 퍼블리싱 결과물이다.

## 빌드/실행

- **빌드 시스템 없음.** `package.json`, 번들러, 트랜스파일러가 없다. 설치할 의존성도 없다.
- 모든 라이브러리는 CDN(Bootstrap/jQuery/popper) 또는 `js/`에 벤더링(slick, datepicker, daterangepicker, moment, star-rating)돼 있다.
- **미리보기는 반드시 로컬 HTTP 서버로 한다.** HTML include가 `fetch`/`.load()` 기반이라 `file://`에서는 CORS로 헤더·푸터가 안 뜬다. `/preview` 커맨드 참고 (`python3 -m http.server`).

## HTML Include 시스템 (이 프로젝트의 핵심 규칙)

페이지는 공통 조각을 직접 담지 않고, 빈 컨테이너(`<header id="header">`, `<footer id="footer">`, `<div id="modals">` 등)만 두고 JS가 `include/**`의 파셜을 jQuery `.load()`로 주입한다. 영역마다 로더 스크립트와 상대경로 깊이가 다르다:

| 영역 | 디렉토리 | 로더 스크립트 | 파셜 경로 | CSS |
|------|----------|---------------|-----------|-----|
| 사용자(루트) | `/` (`index.html` 등) | 인라인 `.load('include/...')` | `include/common/...` (접두사 없음) | `css/custom.css` |
| 사용자(서브) | `sub/`, `member/` | `../js/include_html.js` | `../include/common/header_sub.html` 등 | `../css/custom.css` |
| 호스트 | `host/` | `../js/include_html_host.js` | `../include/common/header_host_sub.html`, `../include/host/...` | `../css/custom.css` + `../css/custom_host.css` |
| 관리자 | `admin/` | `../../js/include_html_admin.js` | `../../include/admin/...` | `css/admin_sidebar.css` |

- 서브페이지에서는 include로 불러온 스크립트가 실행되지 않아, 로더가 마지막에 `$.getScript('../js/custom.js')`로 공통 JS를 다시 로드한다. 이 패턴을 깨지 말 것.
- `#pageNav`의 클래스(`type-a/b/c`, `page-studio|class|performance|audition|store`)가 어떤 검색영역·리스트 파셜을 주입할지 결정한다. `js/include_html.js` 상단 주석 참고.
- **관리자 경로 주의:** `admin/` 페이지는 한 단계 깊이인데도 로더가 `../../`를 쓴다(기존 코드의 특이점). 관리자 페이지를 만들거나 고칠 때는 새 경로를 지어내지 말고 **같은 디렉토리의 기존 파일을 그대로 따라갈 것.**

## 디렉토리 구조

- `index.html`, `index_host.html` — 진입점
- `sub/` — 사용자 카테고리/상세/검색 페이지 (`*_view.html`, `*_search.html`)
- `member/` — 로그인 사용자 영역(장바구니·예약·채팅·회원가입 등)
- `host/` — 호스트(판매자) 관리 페이지(등록·리스트·정산)
- `admin/` — 운영자 관리자 페이지
- `include/` — `.load()`로 주입되는 HTML 파셜 (`common/`, `user/`, `host/`, `admin/`)
- `css/`, `js/`, `img/` — 정적 자산

## 코드 규칙

- 모든 페이지는 `<!DOCTYPE html>` + `<html lang="ko">` + `<title>ART BY US</title>`로 시작한다.
- UI 텍스트는 한국어. Bootstrap 4 유틸리티 클래스 위주 마크업.
- **경로는 절대 추측하지 말 것.** 만들려는 파일과 같은 디렉토리의 형제 파일에서 `../` 깊이·include 스크립트·CSS 링크를 복사해 맞춘다.
- `*_bak.html` 파일은 `.gitignore`에 등록된 백업본이다. 참조·수정하지 말 것.
- 기존 CDN 버전(Bootstrap CSS 4.3.1 / JS 4.4.1 혼재 등)은 사이트 전반에 이미 그렇게 깔려 있으니, 특정 페이지만 임의로 바꿔 불일치를 만들지 말 것.

## 새 페이지 만들기

`new-page` 스킬을 사용한다(`.claude/skills/new-page/`). 영역에 맞는 올바른 boilerplate(head 링크·include 플레이스홀더·로더 스크립트·상대경로)를 자동으로 맞춰 준다.
