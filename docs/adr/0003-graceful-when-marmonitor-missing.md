# 0003 marmonitor가 없거나 실행되지 않으면 안내만 하고 아무것도 설정하지 않는다

- 날짜: 2026-04-01
- 상태: 채택

## 맥락

플러그인이 marmonitor보다 먼저 설치되거나 PATH가 tmux와 셸에서 다를 수 있다. 그때 깨진 상태줄·바인딩을 남기면 tmux 사용이 불편해진다.

## 결정

- `@marmonitor-command`(기본 `marmonitor`) → `/opt/homebrew/bin` → `/usr/local/bin` 순서로 `--version`이 도는 명령을 찾는다.
- 못 찾으면 `display-message`로 설치 안내만 하고 종료한다. statusline 래퍼도 실패하면 빈 출력으로 끝난다.
- `@marmonitor-command`로 개발 checkout 같은 다른 실행 경로를 지정할 수 있다.

## 대안

- 없을 때도 바인딩: 누르면 오류가 나서 버렸다.

## 관련

PR #3(이슈 #2, 커밋 `dbbf16a`), 커밋 `5043812`
