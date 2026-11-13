# Development Guide

> 이전: [[Getting Started]] · 문제가 생기면: [[Troubleshooting]] · 처음으로: [[Home]]

## 1. 프로젝트 구조

```
src/
  calculator.ts       # 순수 계산 함수 (UI 의존성 없음)
  coefficients.json   # 모든 계수 — ADR-0002
  main.ts             # 폼 ↔ 계산 모듈 연결
tests/calculator.test.ts
scripts/sign-build.mjs  # 빌드 산출물 HMAC 서명 (CI Secret 사용)
.github/
  workflows/          # CI, 자동 응답, SLA, 주간 요약
  actions/            # Composite Action
docs/adr/             # 결정 기록
```

## 2. 계산 로직

```
예상 단가 = 기본 단가(팔로워 구간) × 참여율 × 카테고리 × 콘텐츠 유형 × 플랫폼
최소/최대 = 예상 단가 × 0.85 / 1.15
```

- 각 단계에서 원 단위로 반올림합니다 — 이유는 [ADR-0003](https://github.com/ljh3534/oss-sw-project/blob/main/docs/adr/0003-step-rounding-in-breakdown.md).
- 계수를 바꿀 때는 `coefficients.json`만 수정하고 `version`을 올립니다. 경계값 테스트가 깨지면 테스트 기대값도 함께 갱신합니다.

## 3. 작업 흐름 (GitHub Flow)

1. 이슈 생성 또는 할당
2. `git switch -c feat/<짧은-설명>` (규칙: `type/설명`)
3. 커밋: **Conventional Commits** — `feat(calculator): ...`, `fix(form): ...`
4. PR 생성 → 템플릿 체크리스트 작성, `Closes #번호`
5. CI 통과 + 리뷰 `[MUST]` 해결 → **Squash merge** (브랜치 자동 삭제)

자세한 규칙: [CONTRIBUTING](https://github.com/ljh3534/oss-sw-project/blob/main/CONTRIBUTING.md)

## 4. 코드 리뷰

리뷰 코멘트는 태그로 시작합니다: `[MUST]` 병합 전 필수 / `[SHOULD]` 강력 권장 / `[NIT]` 사소함 / `[QUESTION]` / `[PRAISE]`.
기준과 체크리스트: [리뷰 가이드](https://github.com/ljh3534/oss-sw-project/blob/main/docs/REVIEW_GUIDE.md)

### 코드 리뷰 기록

| PR | 내용 | 리뷰 태그 |
|---|---|---|
| [#10](https://github.com/ljh3534/oss-sw-project/pull/10) | 협업 템플릿·기여 가이드 | MUST 1 · SHOULD 2 · NIT 1 |
| [#11](https://github.com/ljh3534/oss-sw-project/pull/11) | OSS 기본 구조 | MUST 1 · SHOULD 2 · NIT 1 |
| [#12](https://github.com/ljh3534/oss-sw-project/pull/12) | 계산 모듈 | MUST 1 · SHOULD 1 · NIT 1 |
| [#13](https://github.com/ljh3534/oss-sw-project/pull/13) | 기본 CI/CD | SHOULD 2 · QUESTION 1 |
| [#14](https://github.com/ljh3534/oss-sw-project/pull/14) | ADR·비동기 워크플로 | MUST 1 · SHOULD 2 |
| [#16](https://github.com/ljh3534/oss-sw-project/pull/16) | 워크플로 최적화 | MUST 1 · SHOULD 2 |

## 5. CI/CD

| 워크플로 | 트리거 | 내용 |
|---|---|---|
| `ci.yml` | PR, main push | 변경 감지 → (코드 변경 시) `reusable-node-ci.yml` 호출 → main이면 Deploy, `CI result` 집계 |
| `reusable-node-ci.yml` | `workflow_call` | Lint → Build(서명) → Matrix Test → Coverage, 설치는 Composite Action `setup-project` |
| `auto-response.yml` | 이슈/PR/Discussion 생성 | 자동 안내 + 라벨 |
| `sla-tracker.yml` | 6시간마다 | 미응답 이슈 24h·PR 48h → `sla-breached` |
| `weekly-summary.yml` | 월 09:00 KST | 주간 요약 이슈 |

Secret `BUILD_SIGNING_KEY`는 저장소 관리자만 설정할 수 있습니다. 포크에서 CI가 서명 단계에서 실패하면 [[Troubleshooting#ci-서명-단계-실패]]를 보세요.

## 6. 설계 결정·토론

- 되돌리기 어려운 결정은 [ADR](https://github.com/ljh3534/oss-sw-project/tree/main/docs/adr)로 남깁니다.
- 큰 변경은 먼저 [Discussions RFC](https://github.com/ljh3534/oss-sw-project/discussions/categories/rfc)에서 토론합니다.
