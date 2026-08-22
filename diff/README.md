# Patches for gdb-mcp

- **Working copy:** `~/Agentic-RE/gdb-mcp` (git submodule)
- **Base commit:** `605220a4bbbbbe2e87629f29dc1136fb970f6525`
- **Upstream:** https://github.com/sarsaeroth/gdb-mcp

## Applying

```bash
cd ~/gdb-mcp
git checkout 605220a4bbbbbe2e87629f29dc1136fb970f6525
git am diff/*.patch
```

Verified: all three apply to a clean checkout at the base commit, reproduce the
working tree exactly (0 differing files), and the resulting server starts and
lists **36 tools**.

## Contents

Takes the server from **22 tools to 36**. The original 22 covered execution
control thoroughly and had **no memory access at all**.

| # | Patch | Adds |
|---|---|---|
| 0001 | memory | `read_memory`, `write_memory`, `search_memory`, **`dump_memory`**, `disassemble`, `memory_map` |
| 0002 | access breakpoints | `set_watchpoint`, `set_catchpoint`, `set_fork_mode`, `set_register`, `step_instruction`, `finish` |
| 0003 | live processes | `attach`, `detach` |

## Verified against gdb 17.1, not just compiled

- **dump_memory** — read a marker string out of a running process, patched it
  with `write_memory`, and confirmed the patch appeared in the dumped file.
- **set_watchpoint** — on a target that decodes a buffer at runtime, a write
  watchpoint stopped **inside the decode routine**, found purely by the write.
  That is the unpacking workflow: you do not need to know where the unpacking
  loop is.
- **attach/detach** — attached to a live process, took a backtrace, detached
  and left it running.

## Three things a real debugger exposed

- `-data-disassemble` has no instruction-count form. Estimating
  bytes-per-instruction returned 2 instructions when 6 were asked for, so the
  count path uses `x/Ni`.
- MI mode 4 groups instructions under **source lines**, so `asm_insns` holds
  `src_and_asm_line` entries. Left alone, an 11-instruction function reports
  as 1. The output is flattened.
- `follow-fork-mode` defaults to **parent**. A sample that forks and works in
  the child leaves the debugger on a process with nothing to do — and it fails
  silently, with execution simply looking uneventful.
