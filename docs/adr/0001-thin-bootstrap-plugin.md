# 0001 플러그인은 tmux 설정만 하는 얇은 부트스트랩으로 두고 로직은 marmonitor에 둔다

- 날짜: 2026-03-29
- 상태: 채택

## 맥락

statusline·attention·jump 판정을 플러그인 셸 스크립트에도 두면 marmonitor와 두 곳에서 따로 고쳐야 하고 버전이 어긋난다.

## 결정

- 플러그인은 marmonitor 명령을 부르는 tmux 옵션·바인딩·상태줄 설정만 한다.
- 판정·표시·정리 로직은 marmonitor CLI(`--statusline`, `attention`, `status-click`, `copy-latest-turn`, `setup`·`uninstall-integration`)에 둔다.

## 대안

- 셸에서 직접 세션 파일 읽기: 두 구현이 생겨 버렸다.

## 관련

`CONTRIBUTING.md` "thin bootstrap layer", 커밋 `2feccd3`
