# Troubleshooting

> 처음이라면: [[Getting Started]] · 개발 규칙: [[Development Guide]] · 처음으로: [[Home]]
> 여기에 없는 문제는 [Discussions Q&A](https://github.com/ljh3534/oss-sw-project/discussions/categories/q-a)에 질문해 주세요.

## npm ci 오류

**증상:** `npm ci can only install packages when your package.json and package-lock.json are in sync`

**원인:** `package.json`만 수정하고 lock 파일을 갱신하지 않음.

**해결:**
```bash
npm install          # lock 파일 갱신
git add package-lock.json
```

**증상:** `EBADENGINE Unsupported engine` → Node 22.12 미만입니다 (Node 20은 2026-04 EOL, Vitest 5 미지원). `nvm install 22 && nvm use`. ([[Getting Started]]의 준비물 참고)

## 개발 서버에서 빈 화면 / 404

**원인:** `vite.config.ts`의 `base`가 `/oss-sw-project/`(GitHub Pages 하위 경로)입니다.

**해결:** `http://localhost:5173/`가 아니라 **`http://localhost:5173/oss-sw-project/`** 로 접속합니다.

## 계산 버튼을 눌러도 오류 메시지가 나옴

| 메시지 | 원인 |
|---|---|
| 팔로워 수는 1,000명 이상이어야 합니다 | 최소 구간(나노) 미만 |
| 참여율 또는 평균 좋아요·댓글 수를 입력해야 합니다 | 좋아요/댓글 칸이 비어 있음 (빈 칸은 0으로 취급하지 않음, PR #12) |
| 참여율이 100%를 초과합니다 | 좋아요+댓글 > 팔로워 수 |

## 테스트가 로컬에서는 통과하는데 CI에서 실패

- **Windows만 실패:** 경로 구분자(`\\`) 또는 줄바꿈(CRLF) 문제일 가능성. 경로는 `node:path`로 다루고 `/`로 정규화하세요.
- **특정 Node 버전만 실패:** Matrix 결과에서 실패한 조합의 로그를 열어 보고, 로컬에서 `nvm use 22` 등으로 재현합니다.

## CI 서명 단계 실패

**증상:** `BUILD_SIGNING_KEY 환경변수가 없습니다`

**원인:**
1. 저장소 Secret이 설정되지 않음 → 관리자가 `gh secret set BUILD_SIGNING_KEY`
2. **포크·Dependabot PR** — GitHub는 이런 PR에 Secret을 전달하지 않습니다. PR에서는 경고(`BUILD_SIGNING_KEY 없음 — 서명/검증을 건너뜁니다`)만 남기고 통과하도록 바뀌었습니다(PR #30). main push·수동 실행(배포 경로)에서는 여전히 실패합니다.
3. Secret을 워크플로 실행 *후에* 만든 경우 → 해당 실행을 **Re-run** (실제로 PR #13에서 겪은 문제)

## ESLint `no-console` 경고

`src/`에서는 `console.warn/error`만 허용합니다. 스크립트(`scripts/`)는 예외입니다. 디버깅용 `console.log`는 커밋 전에 지워 주세요.

## 그래도 안 되면

1. [Issues](https://github.com/ljh3534/oss-sw-project/issues)에서 같은 문제를 검색
2. 없으면 버그 리포트 템플릿으로 이슈 등록 — 자동 응답 봇이 안내하고, 24시간 내 응답이 목표입니다([SLA](https://github.com/ljh3534/oss-sw-project/blob/main/docs/collaboration/async-collaboration.md#4-sla-기준)).
