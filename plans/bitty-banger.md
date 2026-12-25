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

(Filled by the worker in the card commit.)
