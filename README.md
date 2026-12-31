# [b]anger

**A [ranger](https://github.com/ranger/ranger) rewrite in [Blood](https://github.com/anomalyco/blood):
the same keys and `rc.conf`, three terminal columns, and a window with a photo grid.**

[Install](#install) · [First run](#first-run) · [Options](#options) · [Checks](#checks) ·
[Plan](plans/banger.md)

![banger in kitty: the parent folder, three pictures, and a preview of the selected one](assets/image-preview.png)

*A real banger session in kitty on the generated `moon-lander` fixture folder: `assets` in the
current column, three PNGs, and the selected one previewed through kitty's graphics protocol.*

banger is for people who already move through folders with ranger's keys and want a native program
that reads the same `rc.conf`: three columns and your own binds in the terminal, plus a window with
folder columns and a photo grid for the work a terminal does badly.

As a codebase it shows how one tested core can drive two very different interfaces: every command
returns a list of effects instead of touching the disk, so the risky parts of a file manager —
deleting, renaming, permissions, strange file names — are tested without risking a real file. The
core and both interfaces have over **780 tests**.

Both programs run: moving, opening, copying, renaming, deleting, tabs, marks, bookmarks, searching,
tagging, bulk rename, the help pager, code and image previews. Keys are still being audited against
ranger's live key table; see [docs/ranger-behavior.md](docs/ranger-behavior.md).

The name is **ranger** with its first letter swapped for the **b** of Blood: `[b]anger`, command
`banger`. This is a separate project, not made or endorsed by the ranger team; it shares no code with
ranger, and its behaviour was taken from the manual and from watching ranger run.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language | Blood 0.0.25 | Compiles to a native program. Functions declare whether they touch files or start programs, so the compiler shows which code can change your disk. |
| Terminal | Blood's own `tui` package | Draws the screen without another runtime, and can be tested without a terminal. |
| Images in the terminal | kitty's graphics protocol | Shows real pictures. kitty reads PNG files by path, so banger does not decode them. |
| Window | Blood's own `ui` package | Same language and same core as the terminal version. |
| Settings | Your ranger `rc.conf` | No second config to learn or keep in step. |
| Previews | Small outside tools, all optional | `ffmpeg`, `pdftoppm` and others already do this well; a missing tool costs one kind of preview, not the program. |
| Scripts | Bash | Building, checking and installing need nothing else. |

`core/` holds everything both programs share (config, keys, commands, listings, file changes,
previews) and no drawing code. `app/tui/` draws `banger`: a title line, parent and current columns,
a preview and a status line in your terminal's own colors, the preview spanning the bottom half under
100 columns. `app/gui/` draws `banger-gui`; `scripts/` holds build, checks and the installer.

## Benchmarks

Measured with `scripts/bench --json` on 2026-12-24 in a private tmux pane (160×45) on 12 cores at
load average 7.3, with fixtures from `scripts/make-fixtures --large`. Each row is 10 launches; the
key row is 20 presses, judged on its 95th percentile, everything else on the median. Figures include
harness cost of 3.4 ms per capture-pane poll, 1.6 ms pane relay and 0.08 ms control send.

| Measure | Target | Median | Worst | Result |
|---|---|---|---|---|
| `banger` start to first frame, 155-PNG folder | 50 ms | 17.3 ms | 18.8 ms | PASS |
| `/usr/bin` (3,558 entries) listed and sorted by date | 50 ms | 33.9 ms | 60.0 ms | PASS |
| Generated 100,000-file folder, first screen | 300 ms | 415.1 ms | 718.3 ms | **Missed** |
| Key press to frame written (95th percentile) | 8 ms | 4.59 ms | 4.65 ms | PASS |
| Code preview, 120 lines | 30 ms | 24.9 ms | 27.8 ms | PASS |

Image swap and the window's first frame cannot be observed from outside the process, so the bench
reports them as SKIP: one needs kitty graphics bytes, the other needs instrumentation inside
`banger-gui`. The 100,000-file first screen is the one known miss, tracked in the plan.

## Install

You need Blood 0.0.25 on your `PATH` and Clang 19 or later; the build uses this repo's own
`scripts/cc`, and `BANGER_CLANG` picks a different Clang. The window also needs Blood's `ui` native
stack: `wgpu-native` v29 (in `~/.local/share/wgpu-native` unless `WGPU_NATIVE` points elsewhere), a
Vulkan driver, and the Wayland/X11, xkbcommon, FreeType, HarfBuzz and Fontconfig dev packages.

```sh
git clone https://github.com/Kevin-Mok/banger.git
cd banger
git clone --depth 1 -b v0.0.22 https://github.com/anomalyco/blood.git .ref/blood
scripts/install
```

The second clone fetches the Blood packages the build uses; `scripts/vendor` requires exactly
`v0.0.22` in `.ref/blood`. `scripts/install` builds both programs, copies them to `~/.local/bin`
(add that folder to `PATH` if it is missing) and writes a desktop file to `~/.local/share/applications`. It never uses `sudo` and never touches
your shell aliases, ranger config or window manager config. It uses the pinned toolchain when the
installed Blood is newer than the workspace pin, unless `BLOOD_TOOLCHAIN` is already set.

- `--prefix DIR` installs somewhere else, for example `--prefix /tmp/try`; `--dry-run` prints what
  it would do without building or writing; `--uninstall` removes only the files it wrote there.


## First run

```sh
banger              # the folder you are in
banger PATH         # some other folder
banger --gui        # the window
banger-gui PATH     # the window, from the desktop file or a shell
```

`banger --check-config` prints how many key binds loaded and lists any config line it cannot run,
without opening anything. On a phone, run banger on the PC and connect from Termux over SSH
([docs/termux.md](docs/termux.md)).

## Options

```
usage: banger [OPTIONS] [PATH]

  PATH                 folder to open, or a file to select (default: .)
  --selectfile=FILE    open with FILE selected; FILE is never written
  --choosefile=FILE    opening a file quits and writes its path to FILE
  --choosedir=FILE     write the last folder to FILE on quit
  --cmd=COMMAND        run a ranger command at start (repeatable)
  --gui                open the window instead of the terminal
  --check-config       report binds and list lines that cannot run
  --list               print the folder listing
  --json               machine-readable output (needs --list or --check-config)
  --help               show this help and stop
  --version            show the version and stop
  --                   end options, so PATH may start with a dash
```

`BANGER_ICONS=nerd` switches from the default Unicode symbols to Nerd Font private-use glyphs.

## What differs from ranger

- `:delete` moves the file to Trash with `gio trash` (from glib), asking first for a folder or for
  several files; `:delete!` deletes for good and always asks first. Ranger deletes for good.
- `eval` runs only the known patterns; every other line is listed by `banger --check-config`.
- `search_next order=size` and the other `order=` forms are not supported yet, and there is a
  window version, which ranger has none of.
- Everything else aims to behave like ranger: the same keys, the same names when pasting, the same
  sizes. Details are in [docs/ranger-behavior.md](docs/ranger-behavior.md).

Not required, but each adds one preview: `bat` (code beyond the built-in highlighter), `bmd`
(Markdown), `bjq` (JSON), `ffmpeg` (one video frame), `pdftoppm` (first PDF page), `heif-convert`
(HEIC), `convert` (SVG to a cached PNG), `bsdtar` (archives), `xclip` or `xsel` (clipboard).

## Checks

Install-script checks work on any machine:

```sh
bash -n scripts/install
shellcheck scripts/install                    # if it is installed
desktop-file-validate packaging/banger.desktop # if it is installed

p=$(mktemp -d)
scripts/install --prefix "$p"
find "$p" -type f
scripts/install --prefix "$p"        # a second install must also pass
scripts/install --prefix "$p" --uninstall
find "$p" -type f                    # must print nothing
```

Code checks need Blood and Clang:

```sh
scripts/vendor
blood check core app/tui app/gui
blood lint FILE
scripts/check FILE MIN     # check, lint and tests one file; prints PASS FILE N tests
```

`FILE` is a source file and `MIN` the least number of tests it must run, for example
`scripts/check core/listing.blood 14`.

## Honest limits

- Images need kitty and do not work inside tmux.
- Icons default to standard Unicode symbols so they show in Termux; `BANGER_ICONS=nerd` needs the
  font Hack Nerd Font Mono.
- In the window the grid does not turn sideways phone photos upright yet, there are no right-click
  menus, and the window is tested on X11 only.
- Trash on another drive stays on that drive until that Trash is emptied.
- Blood 0.0.25 is itself pre-alpha, so small gaps can still surprise you.

## License

MIT. See [LICENSE](LICENSE).
