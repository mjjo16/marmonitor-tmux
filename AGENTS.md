# marmonitor-tmux 작업 규칙 (사람·AI 공통)

[marmonitor](https://github.com/mjjo16/marmonitor)를 tmux에 붙이는 tpm 플러그인. 셸 스크립트뿐이고 빌드가 없다. 핵심 로직은 marmonitor 본체에 있고 이 레포는 tmux 설정만 한다. 이 파일은 지도다. 자세한 것은 아래 표의 문서를 읽는다.

## 공통 규칙

- `main`에 직접 push하지 않는다. tpm은 `main`을 받아 가므로 `main` merge가 곧 배포다. 브랜치 → PR(base `main`) → merge commit([ADR 0006](docs/adr/0006-main-is-tpm-release.md)).
- 브랜치는 `feature/<이슈번호>-<설명>`, 이슈 없는 작업은 `work/<설명>`. PR 제목은 `[TYPE] 설명`(영어), 커밋은 `<type>: <설명>`.
- 로직을 더하지 않는다. 판정·표시·정리는 marmonitor CLI에 두고 여기서는 부른다([ADR 0001](docs/adr/0001-thin-bootstrap-plugin.md)).
- marmonitor가 없거나 실행되지 않으면 안내만 하고 아무것도 설정하지 않는다([ADR 0003](docs/adr/0003-graceful-when-marmonitor-missing.md)).
- 사용자 설정은 `@marmonitor-*` tmux 옵션으로만 받는다. 옵션 이름·기본값을 바꾸면 README Options를 같은 PR에서 고친다([ADR 0004](docs/adr/0004-tmux-options-and-key-conflicts.md)).
- 시험은 사용자 tmux 서버가 아닌 임시 소켓 서버에서 한다([development](docs/guide/development.md)).
- 정책을 정했으면 `docs/adr/`에 한 건, 규칙·작업 방법이 바뀌었으면 이 파일이나 `docs/guide/`를 같은 PR에서 고친다.

## 작업별 참조

| 작업 | 읽을 문서 |
|---|---|
| 처음 파악 | [README](README.md) → [development](docs/guide/development.md) → [ADR 목록](docs/adr/README.md) |
| 스크립트 수정·시험·배포 | [development](docs/guide/development.md) |
| 문서 쓰기·결정 기록 | [writing-docs](docs/guide/writing-docs.md), [docs/adr](docs/adr/README.md) |
| marmonitor 쪽 동작(statusline·attention·jump) | marmonitor `AGENTS.md`·`docs/guide/tmux.md` |

## 개인 규칙 파일

장비·사람별 규칙은 `AGENTS.local.md`(Claude는 `CLAUDE.local.md`)에 둔다. 둘 다 `.gitignore`에 있어 커밋되지 않는다.

## 충돌 순서

사용자 지시 > `AGENTS.local.md` > 이 파일 > `docs/guide/` > `README.md`·`CONTRIBUTING.md`. ADR은 결정의 근거이고, 규칙과 다르면 규칙을 고치거나 새 ADR을 쓴다.
