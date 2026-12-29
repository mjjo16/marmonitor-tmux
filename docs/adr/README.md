# 결정 기록 (ADR)

이 레포에서 이미 내린 결정과 이유를 남긴다. 쓰는 기준은 [writing-docs](../guide/writing-docs.md#adr).

## 형식

파일 `NNNN-<영문-제목>.md`, 10~20줄.

```markdown
# NNNN 제목(결정을 한 문장으로)

- 날짜: YYYY-MM-DD
- 상태: 채택 | 대체됨(NNNN)

## 맥락
## 결정
## 대안      버린 것과 이유
## 관련      PR·커밋·이슈, 작업 ID
```

작업 ID(`MJ-MAR-NNNN` 등)는 레포 밖 개인 작업 기록의 번호다.

## 목록

| 번호 | 결정 | 상태 | 날짜 |
|---|---|---|---|
| [0001](0001-thin-bootstrap-plugin.md) | 플러그인은 tmux 설정만 하고 로직은 marmonitor에 둔다 | 채택 | 2026-03-29 |
| [0002](0002-cleanup-by-marmonitor-cli.md) | 정리·제거는 marmonitor CLI가 맡고 tpm uninstall hook에 기대지 않는다 | 채택 | 2026-03-29 |
| [0003](0003-graceful-when-marmonitor-missing.md) | marmonitor가 없으면 안내만 하고 아무것도 설정하지 않는다 | 채택 | 2026-04-01 |
| [0004](0004-tmux-options-and-key-conflicts.md) | 사용자 설정은 `@marmonitor-*` 옵션으로 받고, 키가 겹치면 안내 후 덮어쓴다 | 채택 | 2026-03-29 |
| [0005](0005-marmonitor-command-trusted-config.md) | `@marmonitor-command`는 사용자 소유 설정으로 보고 셸 규칙으로 나눈다 | 채택 | 2026-05-25 |
| [0006](0006-main-is-tpm-release.md) | tpm이 받아 가는 `main`이 곧 배포이므로 PR로만 바꾼다 | 채택(2026-12-29 보완) | 2026-04-02 |
