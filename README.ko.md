<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/logo.svg" width="96" height="96" alt="pi-process-tree logo">

# pi-process-tree

**자식 프로세스가 남기고 간 프로세스만 골라서 정리합니다.**

[English](https://github.com/elfenomenokim/pi-process-tree/blob/main/README.md) · [설치](#설치) · [처음 쓰기](#처음-쓰기) · [참고 문서](https://github.com/elfenomenokim/pi-process-tree/blob/main/docs/ko/reference.md)

[![npm](https://img.shields.io/npm/v/pi-process-tree?label=npm)](https://www.npmjs.com/package/pi-process-tree)
[![tests](https://github.com/elfenomenokim/pi-process-tree/actions/workflows/tests.yml/badge.svg)](https://github.com/elfenomenokim/pi-process-tree/actions/workflows/tests.yml)
[![license](https://img.shields.io/github/license/elfenomenokim/pi-process-tree)](https://github.com/elfenomenokim/pi-process-tree/blob/main/LICENSE)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/track.ko.dark.png">
    <img src="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/track.ko.light.png" width="560" alt="guardWorkerChild가 우선순위를 낮추고 3초마다 ps를 읽어 자식이 띄운 프로세스를 지켜봅니다. 5분 동안 CPU를 150% 넘게 쓰면 SIGTERM을 보냅니다. 실행이 끝나면 남은 프로세스에 SIGTERM을, 3초 뒤 SIGKILL을 보냅니다. 신호를 보내기 전마다 시작 시각을 다시 확인합니다.">
  </picture>
</p>

Node.js에서 실행한 명령은 흔히 다른 프로그램을 또 띄웁니다. 명령이 끝나도 그중 일부는 남아서 CPU를 씁니다. 기억해 둔 프로세스 번호만 보고 종료하는 것은 위험합니다. 그 번호를 이미 다른 프로그램이 받았을 수 있습니다. 이 라이브러리는 자식이 실행되는 동안 지켜보면서 번호와 시작 시각을 함께 기억합니다. 3초마다 확인하므로 [아주 짧은 실행은 놓칠 수 있습니다](#알아-둘-것).

이럴 때 씁니다.

- 코드에서 실행한 코딩 에이전트, 빌드 도구, 테스트 러너가 남긴 것을 종료할 때
- 5분 넘게 CPU를 150% 이상 쓰는 손자 프로세스를 종료할 때
- 무거운 자식을 낮은 우선순위로 돌리면서 지켜볼 때 (함수 하나로)

## 왜 쓰나

- **신호를 보내기 전에 다시 확인합니다.** `ps`를 한 번 더 읽고, 번호와 시작 시각이 같은 프로세스에만 보냅니다.
- **직접 띄운 자식은 건드리지 않습니다.** 자기 자신, 부모 프로세스, 1번 프로세스에도 신호를 보내지 않습니다.
- **먼저 SIGTERM을 보냅니다.** `stop()`에서는 무시하는 프로세스에 3초 뒤 SIGKILL을 보냅니다.
- **의존성이 없습니다.** 코드는 파일 하나이며 TypeScript 원본과 JavaScript 판을 함께 배포합니다. 이름에 pi가 있지만 Pi 없이도 씁니다.

부모까지 포함해 트리 전체를 지금 바로 끝내야 하거나 Windows라면 [다른 도구가 더 맞습니다](https://github.com/elfenomenokim/pi-process-tree/blob/main/docs/ko/reference.md#다른-방법).

## 설치

macOS나 Linux, Node.js 22.18 이상이 필요합니다.

```sh
npm install pi-process-tree
```

## 처음 쓰기

`package.json`이 있는 폴더에 `check.mjs`로 저장합니다.

```js
import { spawn } from "node:child_process";
import { trackDescendants } from "pi-process-tree";

// 다른 프로그램을 하나 띄우고 계속 실행되는 자식
const code = "require('child_process').spawn('sleep', ['30']); setInterval(() => {}, 1000)";
const child = spawn(process.execPath, ["-e", code], { stdio: "ignore" });
const tree = trackDescendants(child.pid, { intervalMs: 200 });
await new Promise((r) => setTimeout(r, 1000));

const stopped = await tree.stop();
await new Promise((r) => setTimeout(r, 500));
console.log(`reaped=${stopped.length} root-alive=${child.exitCode === null}`);
child.kill();
```

`node check.mjs`를 실행하면 `reaped=1 root-alive=true`가 나옵니다. `sleep`은 종료되고 내 자식은 그대로라는 뜻입니다.

내 프로그램에서는 `spawn` 바로 뒤에 추적을 시작하고, 자식의 `exit` 이벤트에서 멈춥니다.

```js
import { spawn } from "node:child_process";
import { trackDescendants } from "pi-process-tree";

const child = spawn("npm", ["test"], { stdio: "inherit" });
const tree = trackDescendants(child.pid);

child.on("exit", async () => {
  const stopped = await tree.stop();
  console.log(`stopped ${stopped.length} leftover processes`);
});
```

`close` 이벤트를 쓰지 마세요. 출력을 파이프로 받으면 남은 프로세스가 파이프를 붙잡고 있어서 `stop()`이 너무 늦게 불립니다.

## 알아 둘 것

- **3초마다 확인합니다.** 두 번의 확인 사이에 생겨서 부모를 잃은 프로세스는 보지 못하고 남습니다. 짧게 끝나는 실행에는 `intervalMs`를 `200`처럼 작게 주세요.
- **자식이 실행되는 동안에도 바쁜 프로세스를 종료합니다.** 5분 동안 CPU를 150% 넘게 쓰면 정상적인 멀티스레드 작업이라도 SIGTERM을 보냅니다. `hogSeconds`를 늘리거나, `hogCpu: Infinity`로 끄세요.
- **코드에서 `stop()`을 불러야 합니다.** Ctrl-C로 끝난 프로그램은 부르지 못합니다. 필요하면 `process.on("SIGINT", async () => { await tree.stop(); process.exit(130); })`를 넣으세요.
- **Windows에서는 아무 일도 하지 않고 오류도 내지 않습니다.** `ps`를 쓸 수 없는 곳에서도 마찬가지입니다.
- 시간 초과처럼 자식 자체를 끝내야 할 때는 `child.kill()`을 직접 부르세요.

[변경 기록](https://github.com/elfenomenokim/pi-process-tree/blob/main/CHANGELOG.md) · [기여하기](https://github.com/elfenomenokim/pi-process-tree/blob/main/CONTRIBUTING.md) · [보안](https://github.com/elfenomenokim/pi-process-tree/blob/main/SECURITY.md) · [문제 알리기](https://github.com/elfenomenokim/pi-process-tree/issues/new/choose)

---

남은 프로세스에서 컴퓨터를 지켜 줬다면 [별](https://github.com/elfenomenokim/pi-process-tree) 하나가 다른 사람이 찾는 데 도움이 됩니다.

[MIT 라이선스](https://github.com/elfenomenokim/pi-process-tree/blob/main/LICENSE)
