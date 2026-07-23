# SKALA-FRONT

Full-Stack Engineering (HTML, CSS, JavaScript) 강의 실습 저장소

## 1단원. Web 개요

### 핵심 이론
- **인터넷의 역사**: ARPANET(1960s) → TCP/IP 표준화 → WWW 등장(1990s) → 모바일/Cloud/IoT 시대
- **IP 주소**
  - Private IP: 내부망 전용 주소 (`ipconfig /all` Windows / `ifconfig` macOS)
  - Public IP: 외부 인터넷에서 보이는 주소 (예: whatismyip 사이트)
  - **NAT**: 라우터가 Private IP ↔ Public IP를 매핑 테이블로 변환해주는 기술
- **HTTP 요청 흐름**: 크롬 개발자도구(F12 / Cmd+Option+I) → Network 탭에서 Header, Preview, Response, Timing 확인 가능

### 과제: Project 구성과 index.html 생성
- Folder: `html` / File: `index.html`
- `<title>`: Welcome SKALA
- `<h1>`: 환영 인사
- `<p>`: 스칼라에 오신 것을 환영합니다.

### 이번 단원에서 익힌 도구
- **Emmet**: `!` → HTML5 보일러플레이트 자동생성, `태그{텍스트}` → 태그+텍스트 한번에 생성
- **Live Server**: 저장 시 브라우저 자동 새로고침으로 실시간 확인
- **Git 기초 워크플로우**
  ```bash
  git add .
  git commit -m "feat: 커밋 메시지"
  git push
  ```
- **GitHub 인증**: 2021년 이후 비밀번호 로그인 폐지 → Personal Access Token(PAT) 또는 SSH 키 필수
  - Username: GitHub 아이디
  - Password 입력란: PAT 토큰 값 붙여넣기
  - `git config --global credential.helper osxkeychain` 로 macOS Keychain에 저장하면 이후 재입력 불필요

### 커밋 메시지 컨벤션 (Conventional Commits)
| 타입 | 의미 |
|---|---|
| `feat` | 새 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 수정 |
| `style` | 코드 포맷팅 (기능 변경 없음) |
| `refactor` | 리팩토링 |
| `chore` | 설정/빌드 등 기타 |

---

## 진행 상황

- [x] 1단원: Web 개요 - index.html 생성
- [ ] 2단원: HTML 기초
- [ ] 3단원: HTML Form
- [ ] 4단원: HTML 심화
- [ ] 5단원: CSS 기초
- [ ] 6단원: CSS 심화
- [ ] 7단원: JavaScript 기초
- [ ] 8단원: JavaScript 심화
