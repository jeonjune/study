# 배포 기록

이 저장소가 사이트로 올라가는 방식과, 처음 배포하며 배운 것을 적어둔 문서.
사이트에는 올라가지 않는다(`.assetsignore`의 `*.md`). 다만 공개 저장소라 GitHub에서는 누구나 볼 수 있다.

## 한눈에 보기

```
내 PC                GitHub               Cloudflare 빌드 서버                전 세계 Cloudflare 서버
수정 → commit  →  push (원격 보관)  →  알림 → 복제 → 설치 → 배포  →  가까운 서버가 파일을 내줌 (CDN)
```

| 항목 | 값 |
| --- | --- |
| 저장소 | `jeonjune/study` (GitHub, Public) |
| 호스팅 | Cloudflare Workers + 정적 자산(Static Assets) |
| 프로젝트 이름 | `jeonjune-study` |
| 운영 브랜치 | `main` — push하면 자동으로 운영 사이트에 반영 |
| 다른 브랜치 | push하면 미리보기 주소가 따로 생김 (Preview builds 켜둠) |
| 빌드 명령 | 없음 (순수 HTML) |
| 배포 명령 | `npx wrangler deploy` |

## 저장소 구조

```
study-map/
├── .assetsignore     배포할 때 올리지 않을 파일 목록
├── wrangler.jsonc    Cloudflare 배포 설명서
├── index.html        홈: 과목 고르기
├── README.md         저장소 소개
├── DEPLOY.md         이 문서
└── dev/              과목 1: 개발 (지도 · 사전 · 현황)
```

## 설정 파일

### wrangler.jsonc

```jsonc
{
  "name": "jeonjune-study",          // 대시보드의 프로젝트 이름과 반드시 같아야 함
  "compatibility_date": "2026-12-07", // 처음 배포한 날짜
  "workers_dev": true,                // workers.dev 주소 사용
  "preview_urls": true,               // 브랜치별 미리보기 주소 사용
  "assets": {
    "directory": "."                  // 저장소 맨 위 폴더 전체를 사이트로 올림
  }
}
```

`workers_dev`, `preview_urls`는 안 적어도 기본으로 켜지지만, 안 적으면 배포 로그에 WARNING이 뜬다.

### .assetsignore

```
.git/
wrangler.jsonc
.assetsignore
*.md
```

`assets.directory`가 저장소 맨 위라서, 이게 없으면 설정 파일과 문서까지 사이트에 공개된다. 형식은 `.gitignore`와 같다.

## 처음 배포한 순서 (2026-12-07)

1. 압축 파일을 풀고 `index.html`이 바로 보이는 폴더로 이동
2. GitHub에 빈 저장소 생성 — **README 체크 안 함** (체크하면 첫 push가 충돌)
3. 로컬 저장소 만들고 첫 push

   ```bash
   git init
   git add .
   git commit -m "첫 배포: 공부 지도 홈 + 개발 과목"
   git branch -M main
   git remote add origin https://github.com/jeonjune/study.git
   git push -u origin main
   ```

4. Cloudflare 대시보드 → Compute → Workers & Pages → Create application → From Git repository → GitHub
5. GitHub 권한 승인 화면에서 **Only select repositories → jeonjune/study만** 선택
6. 설정 화면이 Workers 방식(Deploy command: `npx wrangler deploy`)이라, Deploy 전에 `wrangler.jsonc`와 `.assetsignore`를 만들어 push
7. Project name을 `wrangler.jsonc`의 name과 같게(`jeonjune-study`) 맞추고 Deploy
8. 빌드 성공 후 주소 접속, 링크와 사전 기능 확인

## 배포 파이프라인에서 일어나는 일

| 단계 | 첫 배포 소요 | 하는 일 |
| --- | --- | --- |
| Initializing | 28초 | 작업용 임시 컴퓨터(빌드 환경)를 띄움. 시간 대부분이 여기 |
| Cloning | 1초 | GitHub에서 코드 복제 |
| Installing | 0.2초 | 라이브러리 설치. 순수 HTML이라 할 게 없음 |
| Deploying | 31초 | `wrangler deploy`: 설정 읽기 → 제외 목록 거르기 → 파일마다 해시를 계산해 새로 생기거나 바뀐 것만 업로드 → 주소 연결 → 버전 ID 기록 |

업로드 목록의 `no-op-worker.js`는 Cloudflare가 자동으로 붙이는 "아무 일도 안 하는 Worker"다. 서버 코드가 없는 정적 사이트라 파일을 그대로 내주기만 한다.

## 앞으로 고칠 때

```bash
git add .
git commit -m "feat: 무엇을 바꿨는지"
git push
```

push하면 1분 안팎으로 자동 반영된다. 대시보드 Deployments 탭에서 진행 상황과 로그를 볼 수 있다.

### 큰 변경은 브랜치로

```bash
git checkout -b feature/finance
# 파일 수정
git add .
git commit -m "feat: 금융·경제 과목 추가"
git push -u origin feature/finance
```

1. 미리보기 주소에서 먼저 확인
2. GitHub에서 Pull Request 생성 → main에 머지
3. main 머지와 동시에 운영 사이트 반영

### 문제가 생기면

배포마다 버전 ID가 남는다. 대시보드 Deployments 탭에서 이전 버전으로 되돌릴 수 있다.

## 원칙

- **이 저장소가 원본이다.** 다른 곳(claude.ai 등)에서 만든 수정본은 이 저장소에 덮어쓰고 commit한 것만 최신으로 본다.
- 공개 저장소다. 개인 정보, 회사 정보, 비밀번호·키는 절대 올리지 않는다.

## 막혔던 것

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `git add` 때 `LF will be replaced by CRLF` 경고 | 리눅스(LF)와 윈도우(CRLF)의 줄바꿈 방식 차이 | 무시해도 됨. 사이트에 영향 없음 |
| Cloudflare 설정 화면에 Deploy command가 있음 | 새 대시보드는 Pages 대신 Workers 방식으로 안내 | `wrangler.jsonc`로 정적 자산 폴더를 알려주면 됨 |
| 배포 로그 WARNING (`workers_dev`, `preview_urls`) | 설정에 안 적어서 기본값을 쓴다는 안내 | `wrangler.jsonc`에 명시하면 사라짐 |

## 생길 수 있는 문제

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| push 때 403 / Permission denied | PC에 다른 GitHub 계정이 저장돼 있음 | Windows 자격 증명 관리자에서 `git:https://github.com` 삭제 후 다시 push |
| 빌드 실패: 이름 관련 | `wrangler.jsonc`의 name과 프로젝트 이름이 다름 | 둘을 같게 맞춤 |
| 사이트에서 README나 설정 파일이 열림 | `.assetsignore` 누락 | 제외 목록 확인 후 push |
| 첫 화면 404 | `index.html`이 저장소 맨 위에 없음 | 폴더가 한 겹 더 들어가 있는지 확인 |
