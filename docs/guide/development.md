# 개발·시험·배포

결론: 스크립트를 고친 뒤 임시 tmux 소켓 서버에서 `marmonitor.tmux`를 실행해 바인딩·옵션·marmonitor 없음 경우를 확인하고, `main`에 merge하면 사용자가 tpm 갱신(`prefix + U`)으로 받는다.

## 구조

| 파일 | 하는 일 |
|---|---|
| `marmonitor.tmux` | tpm 진입점. marmonitor 확인 → `@marmonitor-*` 옵션 읽기 → 상태줄·클릭·키 바인딩 |
| `scripts/statusline.sh` | `status-format`이 부르는 statusline 래퍼. 실패하면 조용히 빈 출력 |
| `scripts/toggle-dock.sh` | dock pane 열기·닫기 |
| `scripts/copy-latest-turn.sh` | `prefix + y`: 현재 pane AI의 마지막 응답 복사(marmonitor `copy-latest-turn`) |

- marmonitor 찾기 순서: `@marmonitor-command`(기본 `marmonitor`) → `/opt/homebrew/bin/marmonitor` → `/usr/local/bin/marmonitor`.
- 키를 묶기 전에 `tmux list-keys`로 기존 바인딩을 보고, 겹치면 안내 후 덮어쓴다.

## 시험

```sh
S=/tmp/mmt-$$                         # 사용자 서버와 다른 소켓
tmux -S "$S" new-session -d -s t
tmux -S "$S" run-shell "$PWD/marmonitor.tmux"
tmux -S "$S" list-keys | grep -E 'marmonitor|copy-latest-turn'
tmux -S "$S" show -gv 'status-format[1]'
tmux -S "$S" kill-server
```

- PR 템플릿 Checklist를 따른다: marmonitor 있음·없음(`@marmonitor-command`를 없는 명령으로), 사용자 옵션(`@marmonitor-*-key` 등) 적용.
- 셸 문법은 `bash -n marmonitor.tmux scripts/*.sh`로 먼저 본다.
- 사용자 tmux 서버에 `source-file`·`run-shell`로 적용해 보는 것은 실제 설정을 바꾸는 일이다. 필요하면 사용자에게 알리고 한다.

## 배포

- `main` merge가 배포다. 사용자는 tpm `prefix + U`로 받고, 실행 중 서버에 새 바인딩을 넣으려면 `tmux run-shell ~/.tmux/plugins/marmonitor-tmux/marmonitor.tmux`(README Troubleshooting).
- marmonitor CLI의 새 명령·옵션에 기대는 변경은 그 marmonitor 버전이 npm에 나온 뒤 merge한다.
