# BLACK BOX – THE LOST SYSTEM

중학생을 대상으로 하는 3D 컴퓨팅 사고력 추리 어드벤처 웹 게임입니다.  
React + Three.js(3D) 프론트엔드와 Express 기반 실시간 점수판·AI 힌트·관리자 모니터링 서버로 구성되어 있습니다.

## 요구 사항

- **Node.js `>= 22.18.0`** (`node server.ts` 기본 TypeScript 실행 지원)
- npm (또는 bun)

## GitHub에서 내려받아 로컬 실행하기

```bash
# 1. 저장소 복제 및 이동
git clone <YOUR_GITHUB_REPO_URL>
cd blackbox-the-lost-system

# 2. 의존성 설치
npm install

# 3. 환경 변수 파일 생성
cp .env.example .env
```

`.env` 파일에 필요한 값을 설정하세요:

| 변수명 | 필수 여부 | 설명 |
| --- | --- | --- |
| `GEMINI_API_KEY` | 선택 | Gemini AI 힌트 및 소크라테스식 AI 안내자 채팅 사용 시 필요 (미설정 시 내장 기본 힌트로 자동 동작) |
| `ADMIN_PASSCODE` | 선택 | 관리자 페이지 비밀번호 (미설정 시 관리자 페이지 최초 접속 화면에서 직접 설정 가능) |
| `ADMIN_SESSION_SECRET` | 선택 | 서버 재시작 후에도 관리자 세션 서명을 유지하려면 임의의 긴 문자열 지정 |
| `PORT` | 선택 | 서버 포트 (기본값: `3000`) |
| `SCOREBOARD_FILE` | 선택 | 접속자 점수판·관리자 로그 JSON 저장 경로 (기본값: `.blackbox-scoreboard.json`) |

### 개발 모드 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:3000`으로 접속합니다.

### 프로덕션 빌드 및 실행

```bash
npm run build
NODE_ENV=production npm start
```

## GitHub 배포 방법

### 1. GitHub Pages 배포 (정적 3D 게임 + 내장 힌트)
`vite.config.ts`에 `base: '/black-box/'`가 설정되어 있으며 `.github/workflows/deploy.yml`이 포함되어 있습니다.
1. GitHub 저장소 **`Settings > Pages > Build and deployment > Source`**에서 **`GitHub Actions`**를 선택하세요.
2. `main` 브랜치에 푸시하면 자동으로 빌드되어 `https://namooooooo87.github.io/black-box/`에 배포됩니다.
> 참고: GitHub Pages는 정적 파일만 호스팅하므로 3D 탐험, 문제 풀이, 내장 3단계 힌트, 로컬 자동 저장은 모두 정상 작동하지만, 실시간 다인원 팀 점수판·Gemini AI·관리자 대시보드를 사용하려면 아래 Node 서버 호스팅을 이용해야 합니다.

### 2. Node.js 클라우드 배포 (실시간 팀 점수판 · AI · 관리자 포함 전체 기능)

- **Render / Railway / Fly.io**:
  - Build Command: `npm install && npm run build`
  - Start Command: `NODE_ENV=production npm start`
  - Environment Variables에 `GEMINI_API_KEY`, `ADMIN_PASSCODE` 등을 등록하세요.
- **Docker / Google Cloud Run**:
  - 저장소 루트의 `Dockerfile`을 사용해 그대로 컨테이너 빌드 및 배포할 수 있습니다.

## 관리자 페이지 접속 방법

- 게임 시작 화면 하단 또는 상단 HUD의 **`관리자`** 버튼을 누르거나, 주소 뒤에 `?admin=1` 또는 `#admin`을 붙여 접속합니다.
- 서버에 접속한 모든 학생의 실시간 진행률, 구역·좌표, 문제별 정답/오답/힌트 횟수, AI 대화 기록, 활동 로그를 확인하고 CSV로 내보낼 수 있습니다.
