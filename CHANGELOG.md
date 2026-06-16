# Changelog — opendeved/ai-cli-log fork

This is a fork of [alingse/ai-cli-log](https://github.com/alingse/ai-cli-log)
(ISC). Only the suspend/resume handling differs from upstream.

## 1.0.10-opendeved.1

Forked from upstream **1.0.10**.

### Added — Ctrl+Z suspend/resume support (`src/index.ts`)

Upstream puts stdin in raw mode, so Ctrl+Z is delivered as the raw byte `0x1A`
and never becomes `SIGTSTP`; there is also no `SIGCONT` handler, so resuming with
`fg` leaves the terminal in raw mode and unresponsive. This fork:

- **Detects `0x1A` in the stdin handler** and self-suspends: drops raw mode and
  sends `SIGTSTP` to its own process group (`handleSuspend`). The byte is not
  forwarded to the child.
- **Restores raw mode on `SIGCONT`** (`handleContinue`), so `fg` resumes cleanly.
- **Forces a redraw on resume** by briefly toggling the pty row count to emit a
  `SIGWINCH`, so the child TUI (e.g. Claude Code) repaints instead of coming back
  to a blank screen. The settle delay defaults to 100 ms and is configurable via
  the `AI_CLI_LOG_RESUME_REDRAW_MS` environment variable.
- Removes the `SIGCONT` listener in `onExit` to avoid a leak.

### Packaging

- **Commit the built `dist/`** so `npm i -g github:opendeved/ai-cli-log` works
  without a build step. Global git installs run with `--omit=dev`, so `tsc` is
  not available during `prepare`; relying on a build-on-install step fails with
  `tsc: not found`. Shipping `dist/` avoids that.
- `prepare` runs `tsc` when it is available (local clones, CI, `npm publish`)
  and otherwise falls back to the committed `dist/`. Rebuild with
  `npm run build` and commit the result when `src/` changes.

No other behaviour changes from upstream 1.0.10.
