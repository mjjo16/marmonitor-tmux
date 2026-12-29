# 0002 정리·제거는 marmonitor CLI가 맡고 tpm uninstall hook에 기대지 않는다

- 날짜: 2026-03-29
- 상태: 채택

## 맥락

처음에는 `scripts/uninstall.sh`로 제거 때 상태줄·바인딩·dock을 정리했다. tpm은 제거 hook 실행을 보장하지 않는다.

## 결정

- 제거 hook을 두지 않는다. 정리는 marmonitor `uninstall-integration` 흐름이 맡고, README에 수동 정리 방법을 둔다.
- 플러그인은 설치·적용 계층이다.

## 대안

- tpm 제거 hook: 실행되지 않을 수 있어 버렸다.

## 관련

커밋 `84e6518`, README "Important Notes"
