# 0006 tpm이 받아 가는 `main`이 곧 배포이므로 PR로만 바꾼다

- 날짜: 2026-04-02
- 상태: 채택(2026-12-29 직접 push 금지 명시)

## 맥락

tpm은 기본 브랜치를 clone·pull한다. `main`에 들어간 변경은 사용자가 `prefix + U`를 누르는 순간 적용된다. 초기에는 `main`에 직접 커밋한 이력도 있다.

## 결정

- 브랜치 → PR(base `main`) → merge commit. `main`에 직접 push하지 않는다.
- marmonitor 새 기능에 기대는 변경은 그 marmonitor 버전이 npm에 나온 뒤 merge한다.

## 대안

- `main` 직접 커밋(초기 방식): 검토 없이 사용자에게 바로 배포돼 PR 방식으로 바꿨다(PR #3부터).

## 관련

PR #3·#6. 직접 push 금지 명시는 MJ-MAR-0006
