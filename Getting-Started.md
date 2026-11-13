# Getting Started

> 이전: [[Home]] · 다음: [[Development Guide]] · 문제가 생기면: [[Troubleshooting]]

## 1. 준비물

| 도구 | 버전 | 확인 |
|---|---|---|
| Node.js | 22.12 이상 (`.nvmrc` = 22) | `node -v` |
| npm | Node에 포함 | `npm -v` |
| Git | 2.x | `git --version` |

> nvm 사용자는 저장소 폴더에서 `nvm use`만 하면 됩니다.

## 2. 설치

```bash
git clone https://github.com/ljh3534/oss-sw-project.git
cd oss-sw-project
npm ci
```

`npm install`이 아니라 **`npm ci`** 를 씁니다 — `package-lock.json`과 정확히 같은 버전을 설치해 CI와 환경을 맞춥니다. 오류가 나면 [[Troubleshooting#npm-ci-오류]]를 보세요.

## 3. 실행

```bash
npm run dev       # http://localhost:5173/oss-sw-project/
```

기본값(인스타그램 · 5만 팔로워 · 좋아요 1,400 · 댓글 100 · 뷰티 · 릴스)으로 **계산하기**를 누르면 다음이 나와야 합니다.

- 예상 단가: **1,551,420원 ~ 2,098,980원**
- 계산 근거: 기본 단가 900,000원 → 참여율 3.00% ×1.3 → 뷰티/패션 ×1.2 → 릴스/쇼츠 ×1.3 → 인스타그램 ×1.0

## 4. 자주 쓰는 명령

| 명령 | 하는 일 |
|---|---|
| `npm run dev` | 개발 서버 |
| `npm test` | 단위 테스트 (Vitest) |
| `npm run test:coverage` | 커버리지 (기준: lines 90%) |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript 타입 검사 |
| `npm run build` | 프로덕션 빌드 → `dist/` |

## 5. 다음 단계

- 코드를 고치고 싶다면 → [[Development Guide]]
- 계산 공식이 궁금하다면 → [PRD 4장](https://github.com/ljh3534/oss-sw-project/blob/main/PRD.md#4-단가-계산-로직)
