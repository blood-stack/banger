# banger: recognize Bitty image support

Add one environment check to banger so it advertises terminal image support when it runs inside Bitty, while keeping the existing Kitty detection and the tmux refusal exactly as they are. One card, one commit, local only.

## Context

`app/tui/main.blood` decides whether image bytes are sent with:

```blood
/// Kitty is the only terminal that is sent image bytes; tmux drops them, so text shows instead.
fn app_images_available() -> bool needs { std.sys.Env } {
    if !app_env("TMUX", "").is_empty() { return false }
    !app_env("KITTY_WINDOW_ID", "").is_empty()
}
```

Bitty is a separate Blood terminal that speaks the Kitty graphics protocol and will export `BITTY_GRAPHICS=1` to its children. banger must treat that variable as image support outside tmux, and must not change behavior anywhere else.

## Card

| Card | Owned files | Acceptance check | Commit |
|---|---|---|---|
| `banger` | `app/tui/main.blood`, `app/tui/main_tests.blood` | `BITTY_GRAPHICS=1` outside tmux enables image support; Kitty (`KITTY_WINDOW_ID`) still enables it; `TMUX` still disables it; unset variables still disable it | `feat: recognize Bitty image support` |

Rules:

- Change only `app_images_available` and add tests. Do not rename it, do not move it, do not touch `app/tui/kitty.blood` or the transmit path.
- Keep the tmux check first: inside tmux nothing is ever advertised, even with both variables set.
- Outside tmux: `BITTY_GRAPHICS=1` alone is enough. Any other value (empty, `0`, `yes`) does not count.
- Keep the result a pure function of the environment so it stays unit-testable.

## Baseline (recorded 2026-12-25 before this card)

- `env -u DISPLAY blood test` exited 1 with `picked=4133 executed=2852 passed=4072 failed=61 skipped=0 refused=0`; the 61 failures are pre-existing and none are in `app/tui` (log `/tmp/opencode/rb-baseline.log`).
- Acceptance for this card is therefore: banger's own tests pass, `blood check` and `blood lint` exit 0, and the failure count does not increase.

## Worker contract

Read this plan and complete only the `banger` card. Write the failing test first, confirm the expected failure, then make the smallest passing change. Run `env -u DISPLAY blood test banger` (fall back to the full `blood test` only if the name filter is refused), `blood check`, `blood lint`, and a release build of `banger.main`. Record exact commands, exit codes and observed results in the evidence section below, in the same scoped commit. Preserve every existing commit and `scripts/bench`; do not push; do not delegate; do not use worktrees.

## Evidence

Card `banger`, commit `feat: recognize Bitty image support`. Change: `app_images_available` keeps the tmux refusal first, returns true for `KITTY_WINDOW_ID`, then treats `BITTY_GRAPHICS=1` as the last case. New file `app/tui/main_tests.blood` has 5 tests.

- Red: `env -u DISPLAY blood test banger` exit 1. `BITTY_GRAPHICS=1 outside tmux enables image support` failed at `app/tui/main_tests.blood:9`; the other four banger tests passed.
- Green: `env -u DISPLAY blood test app/tui/main_tests.blood` exit 0 with `picked=5 executed=5 passed=5 failed=0 skipped=0 refused=0`.
- `env -u DISPLAY blood test banger` exit 2 with `picked=167 executed=112 passed=167 failed=0 skipped=0 refused=1 cached=55`. The `refused ui.app.guide.main` ffi error and exit 2 are pre-existing: the same command on stashed HEAD gives exit 2 with `picked=162 passed=162 failed=0 refused=1`. Failure count did not increase.
- `blood check core app/tui app/gui` exit 0 (`ok: check`).
- `blood lint app/tui/main_tests.blood` exit 0 (`ok: 0 lint findings`).
- `blood build banger.main --release -o /tmp/opencode/banger-release` exit 0 (`ok: built banger.main`), binary 3,593,664 bytes.
- Deviation from the baseline note: root `blood check` and root `blood lint` exit 1 in this checkout for pre-existing reasons (`ui.app.guide.main` ffi refusal; `lint[needless_clone]` advice on untouched `app/tui/main.blood` lines 61, 66, 255, 636). Both also exit 1 with the card stashed, so the card neither causes nor can fix them without leaving its owned files.
