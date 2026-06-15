# mousecode — Architecture & Direction

A fast Rust TUI for managing git worktrees and the Claude Code sessions running
inside them. Launch it in your home directory, see your repos, spin up a
worktree + branch, start a Claude session in it (backed by tmux so it keeps
running), and watch every agent's progress — and the diffs they produce — from
one overview.

This document captures the agreed direction. It is a living design doc, not a
spec; open questions are flagged at the end.

## Pillars

1. **Speed** — in-process git, no per-frame subprocess calls, minimal allocation.
2. **Responsiveness** — the render loop never blocks on IO; input → visible
   feedback stays imperceptible.
3. **Reliability** — sessions survive crashes and restarts because tmux owns
   them, not mousecode. State is reconstructed from ground truth on launch.

## Mental model

```
repo  ──>  worktree (branch)  ──>  session (Claude running in tmux)
```

A repo has many worktrees; each worktree maps to one branch; each worktree can
have at most one session, which is a tmux session running `claude`.

### Session states

| Glyph | State        | Meaning                                  |
|-------|--------------|------------------------------------------|
| `◐`   | running      | actively working                         |
| `⏸`   | waiting      | needs you — permission prompt / question |
| `✓`/`●`| idle / done | finished, awaiting next prompt           |
| `✗`   | error        | crashed or errored                       |
| `○`   | no session   | worktree exists, nothing running         |

`waiting` is the highest-signal state — it's the cue to jump in — and is
visually emphasized (pulse/highlight) wherever it appears.

## UI design

Visual mockups live in `mockups/` (static HTML/CSS, open `index.html`). Decided
directions:

- **Layout: repo tree + detail.** Left sidebar is a tree of repos with their
  worktrees nested under them, showing inline status. It doubles as the
  "all my agents" overview. The right pane shows detail for the selected item.
- **Progress: distilled status.** The detail pane shows a parsed summary —
  current action, last message, tokens/tools, diff stats — not a raw log tail.
  (A key to expand into a live tail is a possible later addition.)
- **Attach: embedded pane.** Attaching runs the live session *inside* the right
  pane so the sidebar stays visible as a live overview. `tab` (or a tmux-style
  prefix) moves keystroke focus between the tree and the live pane; the titlebar
  shows `[tree]` / `[pane]` for which has focus. `z` zooms the pane to
  full-width; `⎋⎋` detaches (the session keeps running).

### Screens (one region, three modes for the right pane)

The right pane is a single region with three modes, plus supporting flows:

- **Dashboard / browse** — sidebar + distilled detail (`mockups/dashboard.html`).
- **Attached** — sidebar + live embedded session (`mockups/attached.html`).
- **Diff** — file list + unified diff for the selected worktree
  (`mockups/diff.html`), entered with `d`.
- **New worktree** — modal to create branch + worktree and optionally start a
  session with an initial prompt (`mockups/new-worktree.html`), entered with `n`.

## Tech stack

| Concern                     | Choice                                  | Rationale |
|-----------------------------|-----------------------------------------|-----------|
| TUI rendering               | **ratatui** + **crossterm**             | Immediate-mode, double-buffered, cell-diffed redraws. |
| Async runtime               | **tokio**                               | Many concurrent watchers without blocking render. |
| Embedded session pane       | **tui-term** + **portable-pty** + **vt100** | VT parser rendering a live PTY into a ratatui buffer. |
| Git reads (status / diff)   | **gix** (primary), **git2** (fallback)  | In-process diffs, no subprocess latency. See open Q1. |
| Git mutations (worktree add/rm) | shell out to `git worktree`         | Rare; correctness over speed — let real git own it. |
| FS change detection         | **notify**                              | Event-driven diff invalidation instead of polling. |
| Local metadata              | minimal (TOML or `rusqlite`)            | tmux is source of truth; store only what it can't hold. |

## Runtime architecture

### Responsiveness — one render loop that never does IO

Elm-style Model → Update → View, fed by a single event channel. Background
tasks compute expensive things off the render thread and push *results* as
events; the loop folds them into state and repaints only changed cells.

```
 input thread ─┐
 tick (16ms)  ─┤
 session poll ─┼──> mpsc<Event> ──> update(model) ──> ratatui render (cell diff)
 git watcher  ─┤        (main loop: pure, fast, no IO)
 fs notify    ─┘
```

Target a sub-16ms frame. Diffs, status parsing, and git work happen in tokio
tasks; the loop never waits on them.

### Reliability — tmux is the source of truth, not mousecode

mousecode owns no durable state it can lose. tmux holds the sessions; mousecode
is a disposable controller over them.

- **Sessions** are created as `tmux new-session -d -s mc/<repo>/<branch> claude …`.
  The naming convention encodes the repo↔branch↔session mapping, so we don't
  depend on a fragile internal database.
- **Reconcile on launch** by rebuilding the entire model from ground truth:
  `tmux list-sessions` + `git worktree list`. A crash or restart re-discovers
  every running agent and re-attaches. Nothing is lost.
- **Embedded attach** spawns `tmux attach -t mc/...` inside a tui-term PTY.
  Detaching kills only *our attach client*; the tmux session keeps running. We
  forward keystrokes into the PTY and propagate resize (SIGWINCH →
  `tmux refresh-client`) so the embedded grid stays correct.
- **Never auto-destroy.** Kill and remove-worktree always confirm.

### Status detection (running vs waiting vs done)

Recommended: **Claude Code hooks as the primary signal** — each session writes
structured status (state + current tool) to a socket/file mousecode watches —
with **`tmux capture-pane` scraping as a fallback** so a bare shell in a
worktree still shows *something*. See open Q2.

## Module sketch (not yet built)

- `app` — Model, Event, update loop, view dispatch.
- `tui` — ratatui widgets per screen (tree, detail, diff, modal, session pane).
- `sessions` — tmux lifecycle: create / attach / detach / kill / list, naming.
- `git` — gix-backed status & diff, shell-out worktree add/remove.
- `status` — hook listener + capture-pane fallback → session state.
- `watch` — notify + tokio pollers feeding the event channel.

## Open questions

1. **Git engine — gix vs git2.** Lean gix for reads (pure Rust, faster, aligns
   with the speed pillar); fall back to git2 where gix has gaps. Revisit once we
   hit a concrete operation gix can't do cleanly.
2. **Status detection coupling.** Hooks give exact status but couple us to
   Claude Code's hook system; capture-pane scraping is decoupled but brittle.
   Plan is hooks-primary + scrape-fallback; confirm once we prototype a hook.
3. **Local metadata store.** Decide between a flat TOML file and `rusqlite` once
   we know how much we actually need beyond what tmux + the naming convention
   already encode (likely just created-at and the initial prompt).
