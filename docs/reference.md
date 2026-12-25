# pi-process-tree reference

[Back to the README](https://github.com/elfenomenokim/pi-process-tree/blob/main/README.md) · [한국어](https://github.com/elfenomenokim/pi-process-tree/blob/main/docs/ko/reference.md)

## Why an ID is not enough

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/reuse.dark.png">
  <img src="https://raw.githubusercontent.com/elfenomenokim/pi-process-tree/main/docs/diagrams/reuse.light.png" width="560" alt="With the number only, 4321 is your child, the child ends, 4321 becomes your editor, and kill 4321 closes the editor. With number and start time, the new 4321 has another start time and is left alone.">
</picture>

## Exports

| Export | Purpose |
|---|---|
| `trackDescendants(rootPid, opts)` | Read `ps`, remember descendants, stop runaways; returns `{ stop() }` |
| `guardWorkerChild(pid, onNote?)` | Lower the child's priority, then `trackDescendants` |
| `parsePs(output)` | Parse `ps -A -o pid=,ppid=,pcpu=,lstart=` rows |
| `descendantsOf(rows, seeds)` | Every transitive child of the seeds, seeds excluded |
| `updateRemembered(remembered, rows, rootPid, rootStart)` | Next remembered map after one sample |
| `signalTargets(remembered, current, rootPid)` | IDs whose (ID, start time) still matches |
| `hogDecision(hot, rows, now, { rootPid, cpu, seconds, maxGapMs? })` | Next hot map plus IDs to stop now |
| `reopenHogs(hot, pids)` | Clear the stopped mark of IDs a signal did not reach |
| `hogLimits()` | `{ cpu, seconds }` from `PI_WORKER_HOG_*`, with defaults |
| `runawayNote(pid, cpu, seconds)` | One line describing a stopped runaway |
| `withNotes(stderr, notes)` | Append notes to an error text |
| `lowerPriority(pid?)` | Lower a child's scheduling priority after spawn |

`stop()` resolves to the IDs that were sent SIGTERM. A runaway stopped earlier is not in that list; it is reported through `onNote`.

## Options

| Option or variable | Default | Purpose |
|---|---|---|
| `intervalMs` | `3000` | Time between samples |
| `killGraceMs` | `3000` | Wait between SIGTERM and SIGKILL in `stop()` |
| `retryMs` | `500` | Wait before the one retry of a failed `ps` read before a signal |
| `onNote` | none | Receives one line for each stopped runaway |
| `hogCpu` / `PI_WORKER_HOG_CPU` | `150` | CPU percent that counts as busy |
| `hogSeconds` / `PI_WORKER_HOG_SECONDS` | `300` | How long it must stay busy to be stopped |
| `PI_WORKER_NICE` | `10` | Priority value for `guardWorkerChild`; `0` turns it off |

## Limits

- macOS and Linux only. It reads `/bin/ps`. On Windows `trackDescendants` does nothing.
- It samples. A process that starts and ends between two samples is never seen. A process whose parent exited before a sample saw it is never tracked, so it is not stopped.
- New processes are added only while your child is alive.
- If `ps` cannot be read (a container without it, a tight sandbox), nothing is tracked and no error is raised. Errors from `ps` and `kill` are swallowed.
- A failed read changes nothing: it is never taken to mean that processes are gone.
- `ps` shows start times to the second. A process must also still be attached to the tracked tree, but a number reused within the same second cannot be told apart by time alone.
- A runaway needs samples no more than three intervals apart, so a suspended machine does not add up to a stop.
- If your program ends during the grace period of `stop()`, the exit waits for the signalled processes, at most `killGraceMs`, and then sends SIGKILL. A program ended by a signal cannot do that.
- `ps` is run with the C locale, so comma decimals and translated dates do not affect it.

## Other ways to do this

Checked 2026-12-26.

| | What it does | Choose it when |
|---|---|---|
| This library | follows a tree while it runs, stops leftovers and runaways, checks start time | your child leaves programs behind |
| [tree-kill](https://github.com/pkrumins/node-tree-kill) | kills a tree now, including the root; works on Windows | you want the whole thing gone at once |
| [ps-tree](https://github.com/indexzero/ps-tree) | lists descendants; you kill them yourself | you only need the list |
| [fkill](https://github.com/sindresorhus/fkill) | kills by ID, name or port | you know what to kill |
| Node's `detached: true` and `process.kill(-child.pid)` | signals a process group, no package | your child's programs stay in its group |

## Demo

In a clone of the repository:

```console
$ node docs/demo/track.mjs
parsed=3 descendantsOf([101])=202,303
hog: stop=[] (streak just started)
live: root=99191 grandchild-reaped=1 root-alive-after-stop=true
```
