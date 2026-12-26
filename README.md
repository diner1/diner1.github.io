# AIProCare 홈페이지 (정적 사이트)

ChatGPT Sites에서 떼어내 뮤가 직접 관리하기 위한 정적 사이트입니다.
배포 전제: GitHub Pages + 커스텀 도메인 aiprocare.ai (clean URL).

## 파일 구조

- `index.html` — 메인 (상담 신청 폼 #contact 포함)
- `health-check/index.html` — 시스템 무상 진단
- `insights/index.html` — 인사이트 목록
- `insights/<slug>/index.html` — 인사이트 글 3개
- `privacy/index.html` — 개인정보처리방침
- `thanks/index.html` — 상담 신청 완료 안내 (noindex, sitemap 제외)
- `404.html` — 찾을 수 없는 페이지
- `robots.txt`, `sitemap.xml` — 실제 페이지만 등재 (/sample-report 같은 죽은 경로 없음)
- `favicon.svg`
- `assets/style.css`, `assets/main.js` — 인라인 스타일/스크립트 없이 외부 파일로 분리 (CSP 대응)

## 배포 방식 (전환 시)

1. 이 디렉터리를 GitHub 저장소에 올리고 GitHub Pages를 활성화합니다.
2. 도메인 전환 시점에 `CNAME` 파일(내용: `aiprocare.ai`)을 추가합니다. **아직 만들지 않았습니다.**
3. 가비아 DNS에서 aiprocare.ai를 GitHub Pages로 연결합니다
   (apex A 레코드 4개: 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153,
   www는 CNAME → <계정>.github.io). 전환 전 GitHub 공식 문서로 최신 값을 재확인하세요.
4. GitHub Pages 설정에서 Enforce HTTPS를 켭니다. www도 같은 저장소에 연결하면 apex로 리다이렉트됩니다.
5. 전환 후 상담 폼 테스트 제출 1건으로 수신을 확인합니다.

주의: GitHub Pages는 커스텀 응답 헤더(HSTS 등)를 설정할 수 없습니다.
현재 보안 헤더는 CSP·referrer 메타 태그로 가능한 범위만 적용돼 있습니다.
헤더까지 통제하려면 Cloudflare Pages 등 헤더 설정이 가능한 호스팅을 검토하세요.

## 상담 폼 구조

- `index.html`의 form: `action="https://formsubmit.co/diner2002@gmail.com"`, `method="POST"`
- 숨은 필드: `_subject`(메일 제목), `_template=table`, `_next=https://aiprocare.ai/thanks/`, `_honey`(허니팟)
- `_captcha=false`를 넣지 않아 FormSubmit 캡차가 기본 활성화됩니다.
- 개인정보 동의 체크박스는 `required`라 미체크 시 제출되지 않습니다.
- 후속 과제: 수신 이메일 평문 노출을 없애려면 FormSubmit 해시 별칭(alias)을 발급받아
  action의 이메일 부분을 별칭 문자열로 교체하세요. 교체 후 테스트 제출로 수신 확인이 필요합니다.
- 폼 필드 이름을 바꾸면 수신 메일 표의 항목명도 바뀝니다.

## 수정 시 주의사항

- 모든 페이지는 같은 헤더/푸터 마크업을 복사해 사용합니다. 메뉴·연락처를 바꾸면 전 페이지를 함께 수정하세요.
- 새 페이지를 만들면 `sitemap.xml`에 URL을 추가하고, 내부 링크 대상이 실제 파일과 맞는지 확인하세요.
- CSP 메타 태그 때문에 인라인 스크립트/스타일과 외부 리소스는 기본 차단됩니다.
  외부 서비스를 추가하면 CSP 허용 목록도 함께 수정해야 합니다.
- 개인정보 수집 항목·보유기간을 바꾸면 폼 동의 안내와 `privacy/index.html`을 함께 수정하세요.

## 남은 결정 사항

- Google Analytics: 측정 ID 미확보로 스크립트를 넣지 않았습니다. 넣을 위치는 각 HTML의 `</head>` 직전이며,
  추가 시 CSP에 `https://www.googletagmanager.com`·`https://www.google-analytics.com` 허용과
  개인정보처리방침 5항(현재 "방문 통계 도구와 쿠키를 사용하지 않습니다") 수정이 함께 필요합니다.
- LinkedIn 프로필 URL: 기존 사이트에 링크가 있었으나 URL을 확보하지 못해 생략했습니다.
  URL을 확인하면 메인 대표 소개 영역과 푸터에 추가하세요.
- 사업자 정보(상호·대표자·사업자등록번호·주소)와 이용약관은 아직 게시하지 않았습니다.
- og:image는 아직 없습니다. 공유 이미지를 만들면 각 페이지 head에 og:image를 추가하세요.
