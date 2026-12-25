# pi-process-tree 참고 문서

[README로 돌아가기](https://github.com/elfenomenokim/pi-process-tree/blob/main/README.ko.md) · [English](https://github.com/elfenomenokim/pi-process-tree/blob/main/docs/reference.md)

## 번호만으로는 안 되는 이유

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/reuse.ko.dark.png">
  <img src="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/reuse.ko.light.png" width="560" alt="번호만 기억하면, 4321이던 자식이 끝난 뒤 4321을 편집기가 받고 kill 4321이 편집기를 닫습니다. 번호와 시작 시각을 함께 기억하면 새 4321은 시작 시각이 달라 그대로 둡니다.">
</picture>

## 내보내는 함수

| 함수 | 하는 일 |
|---|---|
| `trackDescendants(rootPid, opts)` | `ps`를 읽어 자손을 기억하고 폭주를 멈춤. `{ stop() }`을 돌려줌 |
| `guardWorkerChild(pid, onNote?)` | 자식의 우선순위를 낮춘 뒤 `trackDescendants` |
| `parsePs(output)` | `ps -A -o pid=,ppid=,pcpu=,lstart=` 출력 읽기 |
| `descendantsOf(rows, seeds)` | seeds의 모든 자손(seeds 제외) |
| `updateRemembered(remembered, rows, rootPid, rootStart)` | 한 번 확인한 뒤의 기억 목록 |
| `signalTargets(remembered, current, rootPid)` | (번호, 시작 시각)이 여전히 같은 번호 |
| `hogDecision(hot, rows, now, { rootPid, cpu, seconds, maxGapMs? })` | 바쁜 목록과 지금 멈출 번호 |
| `reopenHogs(hot, pids)` | 신호가 가지 않은 번호의 멈춤 표시 지우기 |
| `hogLimits()` | `PI_WORKER_HOG_*`에서 읽은 `{ cpu, seconds }` |
| `runawayNote(pid, cpu, seconds)` | 멈춘 폭주 프로세스를 설명하는 한 줄 |
| `withNotes(stderr, notes)` | 오류 글에 메모 덧붙이기 |
| `lowerPriority(pid?)` | 띄운 자식의 우선순위 낮추기 |

`stop()`은 SIGTERM을 보낸 번호를 돌려줍니다. 그 전에 폭주로 멈춘 것은 이 목록에 없고 `onNote`로 알려 줍니다.

## 옵션

| 옵션 또는 환경 변수 | 기본값 | 용도 |
|---|---|---|
| `intervalMs` | `3000` | 확인 간격 |
| `killGraceMs` | `3000` | `stop()`에서 SIGTERM과 SIGKILL 사이의 시간 |
| `retryMs` | `500` | 신호 직전 `ps` 읽기에 실패하면 한 번 다시 읽기 전 대기 |
| `onNote` | 없음 | 폭주를 멈출 때마다 한 줄 받기 |
| `hogCpu` / `PI_WORKER_HOG_CPU` | `150` | 바쁘다고 보는 CPU 퍼센트 |
| `hogSeconds` / `PI_WORKER_HOG_SECONDS` | `300` | 이 시간 동안 계속 바쁘면 멈춤 |
| `PI_WORKER_NICE` | `10` | `guardWorkerChild`의 우선순위 값. `0`이면 끔 |

## 한계

- macOS와 Linux에서만 동작합니다. `/bin/ps`를 읽습니다. Windows에서 `trackDescendants`는 아무것도 하지 않습니다.
- 일정 간격으로 확인합니다. 두 확인 사이에 생겼다 끝난 프로세스는 보지 못합니다. 확인하기 전에 부모가 끝난 프로세스는 추적하지 않으므로 멈추지도 않습니다.
- 새 프로세스는 내 자식이 살아 있는 동안에만 목록에 넣습니다.
- `ps`를 읽을 수 없으면(`ps`가 없는 컨테이너, 좁은 샌드박스) 아무것도 추적하지 않고 오류도 내지 않습니다. `ps`와 `kill`의 오류는 삼킵니다.
- 읽기에 실패하면 아무것도 바꾸지 않습니다. 프로세스가 사라졌다고 보지 않습니다.
- `ps`의 시작 시각은 초 단위입니다. 추적 중인 트리에 여전히 붙어 있는지도 보지만, 같은 초에 번호가 다시 쓰이면 시각만으로는 구분할 수 없습니다.
- 폭주 판정은 확인 간격의 세 배 안에 이어진 결과만 셉니다. 컴퓨터가 잠들었던 시간은 쌓이지 않습니다.
- `stop()`의 대기 시간 안에 내 프로그램이 끝나면, 신호를 보낸 프로세스를 최대 `killGraceMs`까지 기다렸다가 SIGKILL을 보내고 끝납니다. 신호를 받아 죽는 프로그램은 그럴 수 없습니다.
- `ps`는 C 로캘로 실행합니다. 소수점을 쉼표로 쓰거나 날짜를 번역하는 언어 설정의 영향을 받지 않습니다.

## 다른 방법

2026-12-26에 확인했습니다.

| | 하는 일 | 이럴 때 고르세요 |
|---|---|---|
| 이 라이브러리 | 도는 동안 트리를 따라가다 남은 것과 폭주를 멈춤. 시작 시각 확인 | 자식이 프로그램을 남길 때 |
| [tree-kill](https://github.com/pkrumins/node-tree-kill) | 루트까지 트리 전체를 지금 종료. Windows 지원 | 전부 한 번에 없애야 할 때 |
| [ps-tree](https://github.com/indexzero/ps-tree) | 자손 목록만 줌. 종료는 직접 | 목록만 필요할 때 |
| [fkill](https://github.com/sindresorhus/fkill) | 번호, 이름, 포트로 종료 | 무엇을 끝낼지 알 때 |
| Node의 `detached: true`와 `process.kill(-child.pid)` | 프로세스 그룹에 신호. 패키지 불필요 | 자식의 프로그램이 같은 그룹에 머물 때 |

## 데모

저장소를 받은 폴더에서 실행합니다.

```console
$ node docs/demo/track.mjs
parsed=3 descendantsOf([101])=202,303
hog: stop=[] (streak just started)
live: root=99191 grandchild-reaped=1 root-alive-after-stop=true
```
