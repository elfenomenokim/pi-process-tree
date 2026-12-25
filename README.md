<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/logo.svg" width="96" height="96" alt="pi-process-tree logo">

# pi-process-tree

**Stop the processes your child left running, and only those.**

[한국어](https://github.com/elfenomenokim/pi-process-tree/blob/main/README.ko.md) · [Install](#install) · [First use](#first-use) · [Reference](https://github.com/elfenomenokim/pi-process-tree/blob/main/docs/reference.md)

[![npm](https://img.shields.io/npm/v/pi-process-tree?label=npm)](https://www.npmjs.com/package/pi-process-tree)
[![tests](https://github.com/elfenomenokim/pi-process-tree/actions/workflows/tests.yml/badge.svg)](https://github.com/elfenomenokim/pi-process-tree/actions/workflows/tests.yml)
[![license](https://img.shields.io/github/license/elfenomenokim/pi-process-tree)](https://github.com/elfenomenokim/pi-process-tree/blob/main/LICENSE)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/track.dark.png">
    <img src="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/track.light.png" width="560" alt="guardWorkerChild lowers the priority and watches what the process starts by reading ps every 3 seconds. A process over 150% CPU for 5 minutes gets SIGTERM. When the run is over, what is left gets SIGTERM and, after 3 seconds, SIGKILL. The start time is checked again before every signal.">
  </picture>
</p>

A command you start from Node.js often starts other programs. When it ends, some keep running and use your CPU. Killing them by a remembered process ID is risky, because the system may have given that number to something else. This library watches while your child runs and remembers each one by ID and start time. It looks every 3 seconds, so [a very short run can slip past](#before-you-use-it).

Use it to:

- clean up after a coding agent, build tool or test runner that you start from your code
- stop a grandchild that stays above 150% CPU for five minutes
- run a heavy child at low priority and watch it, with one call

## Why use it

- **Checked again before every signal.** It reads `ps` once more and signals only a process with the same ID and start time.
- **Never your child itself.** It also never signals its own process, its parent or process 1.
- **SIGTERM first.** In `stop()`, what ignores it gets SIGKILL after three seconds.
- **No dependencies.** One file, with TypeScript types and plain JavaScript. It does not need Pi, despite the name.

To kill a whole tree right now, including the parent or on Windows, [another tool fits better](https://github.com/elfenomenokim/pi-process-tree/blob/main/docs/reference.md#other-ways-to-do-this).

## Install

You need macOS or Linux and Node.js 22.18 or newer.

```sh
npm install pi-process-tree
```

## First use

Save this as `check.mjs` next to your `package.json`:

```js
import { spawn } from "node:child_process";
import { trackDescendants } from "pi-process-tree";

// A child that starts another program and keeps running.
const code = "require('child_process').spawn('sleep', ['30']); setInterval(() => {}, 1000)";
const child = spawn(process.execPath, ["-e", code], { stdio: "ignore" });
const tree = trackDescendants(child.pid, { intervalMs: 200 });
await new Promise((r) => setTimeout(r, 1000));

const stopped = await tree.stop();
await new Promise((r) => setTimeout(r, 500));
console.log(`reaped=${stopped.length} root-alive=${child.exitCode === null}`);
child.kill();
```

Run `node check.mjs`. It prints `reaped=1 root-alive=true`: the `sleep` was stopped and your child was not.

In your program, start tracking right after `spawn` and stop on the child's `exit` event:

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

Do not wait for `close` instead: with piped output, a leftover process holds it open, so `stop()` would run too late.

## Before you use it

- **It looks every 3 seconds.** A process that starts and loses its parent between two looks is not seen, and stays running. For short runs, pass a smaller `intervalMs`, such as `200`.
- **It stops busy processes while your child runs.** Any descendant above 150% CPU for five minutes gets SIGTERM, even a normal multi-threaded job. Raise `hogSeconds`, or pass `hogCpu: Infinity` to turn this off.
- **Your code has to call `stop()`.** A program killed by Ctrl-C does not, unless you add `process.on("SIGINT", async () => { await tree.stop(); process.exit(130); })`.
- **On Windows it does nothing,** and reports no error. The same happens where `ps` is blocked.
- To end the child itself, for example on a timeout, call `child.kill()` yourself.

[Changelog](https://github.com/elfenomenokim/pi-process-tree/blob/main/CHANGELOG.md) · [Contributing](https://github.com/elfenomenokim/pi-process-tree/blob/main/CONTRIBUTING.md) · [Security](https://github.com/elfenomenokim/pi-process-tree/blob/main/SECURITY.md) · [Report a problem](https://github.com/elfenomenokim/pi-process-tree/issues/new/choose)

---

If it saved your machine from a leftover process, a [star](https://github.com/elfenomenokim/pi-process-tree) helps others find it.

[MIT License](https://github.com/elfenomenokim/pi-process-tree/blob/main/LICENSE)
