# yt-dlp GUI

A modern desktop frontend for [yt-dlp](https://github.com/yt-dlp/yt-dlp), built with CustomTkinter.

## Features

- **Video download** — single URL with format selection (resolution/codec)
- **Audio extraction** — mp3, opus, m4a, flac, wav, vorbis with quality control
- **Playlist/batch download** — full playlists with optional range filtering
- **Format selection** — presets or pick specific formats after fetching info
- **Native file picker** — uses your system's file browser (zenity/kdialog)
- **HiDPI support** — auto-scales for high-resolution displays
- **Progress tracking** — real-time speed, ETA, and progress bar

## Requirements

Three of these are **system** packages — a virtualenv links against them and
`pip` cannot supply them, so a missing one is not fixed by reinstalling.

| Requirement | Needed for | Package |
|---|---|---|
| Python 3.10+ | everything | |
| **Tk / tkinter** | the GUI itself | `python3-tk` (Debian) · `python3-tkinter tk` (Fedora) · `tk` (Arch) |
| ffmpeg | merging video+audio, audio extraction | `ffmpeg` — optional, but most downloads want it |
| **deno** | **YouTube downloads only** | JS runtime for yt-dlp's EJS player challenge |

`install.sh` checks all of these up front and prints the right command for your
distro — it detects apt, dnf/yum, pacman, zypper, apk, xbps, emerge and brew.

**Missing Tk** looks like this, and no amount of `pip install` will fix it:

```
ImportError: libtk8.6.so: cannot open shared object file: No such file or directory
```

**Missing deno** means YouTube URLs fail with an extractor error while other
sites still work. The app warns you in its log when you start a YouTube
download without it.

## Install

```bash
git clone <repo-url> ~/Projects/ytdlp-gui
cd ~/Projects/ytdlp-gui
bash install.sh
```

Creates a virtual environment, installs dependencies, and adds a desktop entry.
It is **idempotent** — re-run it any time; you never need to uninstall first.

### Options

```bash
bash install.sh --with-deno    # also install deno
bash install.sh --help
```

`--with-deno` is opt-in because deno is third-party software from outside your
distribution's repositories. When asked, the installer downloads the official
release archive and **verifies its published SHA-256** before extracting to
`~/.local/bin/deno` — rather than piping a remote script into a shell. If your
distro packages deno (Arch, Alpine, Homebrew), prefer that and skip the flag.

### Where the venv goes

Normally the project directory. **If the project sits on a shared or network
mount** — a VM passthrough, NFS, SMB — the installer detects it and puts the
venv on local disk under `~/.local/share/ytdlp-gui/` instead. Two reasons:
`site-packages` is thousands of small files and every stat would cross the
mount, and a venv's internal shebangs are absolute, so one shared between
machines breaks on whichever machine didn't create it.

Override with `YTDLP_GUI_VENV=/path/to/venv bash install.sh`.

Every run ends by accounting for the venvs it did **not** choose, because a
venv nothing points at is a copy of yt-dlp nothing will ever upgrade — still on
disk, still importable, and still what a vulnerability scanner reads. A
superseded venv from the same machine (the usual cause is the project moving
onto or off a shared mount) is removed once the new one has installed and
verified. Another machine's venv in a shared folder is never touched; it is
listed with its yt-dlp version, so a stale one is visible from whichever
machine runs the installer next. With `YTDLP_GUI_VENV` set, nothing is removed
and everything else is only listed.

## Keeping yt-dlp and deno current

The download engine is yt-dlp, which releases every few weeks. Sites change
how they serve media, extractors break in response, and security fixes arrive
in the same stream rather than on a separate branch — an install that resolved
the dependency once and never looked again stops working correctly some weeks
later, without saying so.

The header therefore shows the installed engine version beside the application
version. Once a day at most, the application asks PyPI whether a newer release
exists; when there is one, the version turns orange and an **Update** button
appears next to it. Nothing is installed until that button is pressed, and the
result — including a failure — is written to the status line and the log. The
new version takes effect at the next launch, because the old one is already
loaded into the running process.

To ask at any time, press **Check for updates** at the end of that row. It asks immediately, ignoring the once-a-day limit, and answers directly under the button with a short verdict and the time of the check ("Up to date · checked 14:32", "Update available", "Update check failed"), so a check that finds nothing still visibly happened and a repeated one is told apart from the last. The full answer for both engines also goes to the status line and the log.

To switch the daily question off, add this to `~/.config/ytdlp-gui/settings.conf`:

```
check_updates=0
```

The version is still displayed; only the unprompted check stops. **Check for
updates** still works, since pressing it is the person asking. The upgrade runs
`pip install --upgrade` inside the application's own virtual environment and
refuses to run anywhere else, so it cannot disturb a system Python.

The button upgrades more than yt-dlp itself. It also moves
`youtube-transcript-api`, which scrapes the same site and decays the same way,
and it uses pip's eager strategy so the libraries underneath both — `requests`,
`urllib3`, the `certifi` CA bundle — move too. pip's default leaves those at
whatever install day resolved for as long as they meet yt-dlp's floors, which
are years old; that is where HTTP-stack advisories accumulate. The window
toolkit is deliberately not touched by the button. Re-running `bash install.sh`
refreshes everything, the toolkit included.

deno gets the same treatment, because it is the other engine: yt-dlp runs
YouTube's player challenge — code the site supplies — inside it, sandboxed, on
every YouTube download, and documents 2.3.0 as the oldest release it supports.
The header shows the installed deno version, and says so when it is below that
floor. What happens beyond that depends on who owns the binary:

- A deno installed with `--with-deno` lives in `~/.local/bin`, where nothing
  else updates it. The application asks the vendor's release pointer
  (`dl.deno.land`) for the newest version under the same daily throttle and the
  same `check_updates` switch, and offers an **Update** button that runs
  `deno upgrade`. deno is started afresh for each download, so the new version
  is in effect at once, with no restart.
- A deno from a distribution package is shown as `(system package)` and never
  compared against upstream. The package manager keeps it current, the
  application could not replace it, and a permanent warning about an upgrade it
  cannot perform would only teach the eye to ignore that line.

ffmpeg and Tk belong to the system package manager and sit outside all of this.

## Uninstall

```bash
bash uninstall.sh              # list what would go, then confirm
bash uninstall.sh --dry-run    # list only, change nothing
bash uninstall.sh --purge      # also delete settings (~/.config/ytdlp-gui)
bash uninstall.sh --all-hosts  # also other machines' venvs (shared mounts)
```

Removes this machine's venv, the launcher, and the desktop entry; keeps your
settings unless `--purge`. On a shared project folder it will **not** touch a
venv belonging to another machine, and it never removes deno.

## Usage

Launch from your app menu, or run the path the installer prints at the end —
it varies by machine and by where the venv landed:

```bash
~/.local/share/ytdlp-gui/venv-$(uname -n)/bin/python ~/Projects/ytdlp-gui/ytdlp_gui.py
```

### Display scaling

The **UI Scale** dropdown in the header sets the size of the interface and
remembers the choice. On **Auto** it follows the display scaling the desktop
publishes as `Xft.dpi` — a KDE or GNOME session at 200% gives a 2x interface —
and falls back to 1x when the session publishes nothing.

Auto also keeps text and widgets in step. Tk and the font renderer each convert
between pixels and points using a different idea of the display's DPI, and a
scaled desktop session is where the two diverge: text and the rounded widget
corners come out several times too large while the widgets themselves stay at
their true pixel size, so labels spill out of their buttons. The app reads the
DPI the renderer is using and hands Tk the same number at startup.

Two environment variables override the automatic behavior:

| Variable | Effect |
|---|---|
| `YTDLP_GUI_SCALE` | Interface scale factor, e.g. `1.5`. Outranks the dropdown. |
| `YTDLP_GUI_DPI` | Display DPI to assume, e.g. `192`. For sessions that publish none, or publish one that does not match what is on screen. |

## Credits

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — video/audio download engine
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) — modern UI framework
- App icon: [Snake SVG](https://www.svgrepo.com/svg/500119/snake) from [SVG Repo](https://www.svgrepo.com) (CC0 / Public Domain)

## License

MIT
