# 0005 `@marmonitor-command`는 사용자 소유 설정으로 보고 셸 규칙으로 나눈다

- 날짜: 2026-05-25
- 상태: 채택

## 맥락

`@marmonitor-command`에 따옴표가 든 경로(`"node /path with space/bin/marmonitor.js"`)를 넣으면 단순 단어 분리가 경로를 깨뜨렸다.

## 결정

- `copy-latest-turn.sh`는 `eval "set -- $MARMONITOR_CMD"`로 셸 규칙(따옴표 유지)대로 나눈다.
- 이 값은 `.tmux.conf` 바인딩 줄과 같은 신뢰 수준의 사용자 설정이다. 외부 입력에서 받게 되면 이 방식을 버리고 tmux 옵션의 인자 배열로 바꾼다.

## 대안

- `read -ra` 단어 분리: 따옴표 경로가 깨져 버렸다.

## 관련

PR #6(이슈 #5 F2·F8)
