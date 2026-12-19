# tmux_player

Music widget for **tmux** in a single file (`.tmux_music`), in the style of
`.tmux_kube`. Shows in the status bar the song playing in **any MPRIS player**
on the system (Spotify, Chrome/Chromium, Firefox, VLC, cmus, mpd, …) by
querying D-Bus directly, with a **color braille cover-art thumbnail** and the
track text. Press `prefix + M` to open a *popup* with the cover art at full size.

No dependency on `playerctl`, `mpc`, or third-party tmux plugins: just a single
bash script + a Python block that speaks MPRIS over D-Bus.

```
 ⣿⡇⣿⣟⢻⡇ ⢿⣉ Huge Breakdown — MANSA · Huge Breakdown
 └────────┘ └──────────────────────────────────────────────┘
  thumbnail     title — artist · album
  (color braille)
```

---

## Features

- **Single MPRIS source** (D-Bus / `org.mpris.MediaPlayer2`). Automatically
  picks the player with music: `Playing` takes priority over `Paused`.
- **Thumbnail in the bar**: 12 columns of color braille dots (each cell =
  2×4 px, 256 colors). Preserves the *shape* of the cover, not just blocks.
- **Bar text** truncated to 60 characters (`♫` if playing, `⏸` if paused).
- **Popup** (`prefix + M`) with the cover art rendered via `chafa` + metadata;
  closes on any key.
- **Cache + poller architecture**: the `daemon` queries MPRIS in the background
  and writes the final line to a cache; the bar's `#()` just dumps the cache,
  so it responds instantly (slow `#()` in tmux never show their output).
- Single file, no plugins, no tmux dependencies.

---

## Dependencies

### Required

| Dependency | For | Packages |
|---|---|---|
| **tmux ≥ 3.2** | `display-popup` (popup) and `status-format` (multi-bar). | `tmux` |
| **python3 + PyGObject** (`gi.repository`: Gio, GLib) | Read MPRIS over D-Bus. **Without this, no song is detected.** | Debian/Ubuntu: `python3-gi` · Fedora: `python3-gobject` · Arch: `python-gobject` |
| **An active MPRIS player** | Source of the metadata (Spotify, Chrome with media, VLC, cmus, mpd…). | — |
| **Terminal with 256 colors and UTF-8** | Thumbnail colors and glyphs `♫ ⏸ …`. | — |

> `bash` is implicit (the script is `#!/bin/bash`).

### Optional (recommended)

| Dependency | For | If missing… |
|---|---|---|
| **python3-pillow** (PIL) | Draw the braille thumbnail in the bar. | Bar shows text only, no thumbnail. |
| **Braille font** (U+2800–U+28FF) | Render the dots `⠁⠃⡇…` in the terminal. | Thumbnail looks like boxes/spaces. |
| **chafa** | Paint the cover art in the popup. | Popup shows text only. |
| **curl** | Download `http(s)://` cover art in the popup. | Only affects online covers (`file://` still works). |
| **flock** (`util-linux`) | Prevent duplicate pollers. | Script detects it and continues without locking. |

Packages for the optional ones:

| Dependency | Debian/Ubuntu | Fedora/RHEL | Arch |
|---|---|---|---|
| Pillow | `python3-pil` | `python3-pillow` | `python-pillow` |
| chafa | `chafa` | `chafa` | `chafa` |
| curl | `curl` | `curl` | `curl` |
| flock | `util-linux` | `util-linux` | `util-linux` |

Example (Debian/Ubuntu):

```sh
sudo apt install python3-gi python3-pil chafa curl util-linux
```

### Braille font

The thumbnail uses braille dots (U+2800–U+28FF). Install any font that covers
them — **Nerd Fonts** (JetBrainsMono, FiraCode, Agave…), or fonts like
DejaVu/Noto usually include them. Check which fonts you have installed:

```sh
fc-list :charset=2800        # list fonts with braille dot U+2800
```

And set that font in your terminal (e.g. `AgaveNerdFontMono` or `JetBrainsMonoNerdFont`).
If the thumbnail looks like boxes, your active font doesn't include the braille block.

---

## Installation

The script is `.tmux_music` (a "hidden" file). Copy or symlink it to your `$HOME`
and make it executable:

```sh
# Option A — symlink (recommended: the repo stays as the single source)
ln -sf ~/github/tmux_player/.tmux_music ~/.tmux_music

# Option B — copy
cp ~/github/tmux_player/.tmux_music ~/.tmux_music

chmod +x ~/.tmux_music
```

> On other machines: clone/copy this folder (e.g. to `~/github/tmux_player`),
> then repeat the two commands above.

---

## tmux integration

Add these lines to your `~/.tmux.conf`:

```tmux
# === tmux_player (MPRIS music widget) ===
set -g status 2                                                  # enable the 2nd status bar
set -g status-interval 5                                          # bar refresh (seconds)

# Music on the 2nd bar, right-aligned (+ clock).
setw -g status-format[1] "#[align=right]#($HOME/.tmux_music)  %A %Y-%m-%d %H:%M"

# Background MPRIS poller (required: slow #() never show output).
run-shell -b "$HOME/.tmux_music daemon"

# prefix + M -> popup with cover art (closes on any key).
bind M display-popup -E -T tmux-music "$HOME/.tmux_music popup"
```

Reload the configuration:

```
prefix + r        # or:  tmux source-file ~/.tmux.conf
```

The `daemon` starts automatically via `run-shell -b` on reload. Within 1–2 seconds
the bar starts showing the song.

### If you already have a second bar configured

If your `~/.tmux.conf` already uses `status-format[1]` for something else, don't
replace it: simply insert `#($HOME/.tmux_music)` wherever you want on that line.
For example, to place it on the right of an existing bar:

```tmux
setw -ag status-format[1] "#[align=right]#($HOME/.tmux_music)"
```

### If you prefer a single bar

Without `status 2`, you can put the music on the single bar via `status-right`:

```tmux
set -g status-right "#($HOME/.tmux_music)  %A %H:%M"
```

(The `daemon` and `bind M` are still needed either way.)

---

## Usage and tuning

| Action | How |
|---|---|
| See the song in the bar | Automatic (poller every `POLL` seconds). |
| Open the popup with cover art | `prefix + M` |
| Close the popup | Any key |

Editable parameters at the top of `.tmux_music`:

| Variable | Default | Meaning |
|---|---|---|
| `MAXLEN` | `60` | Max width of the text in the bar. |
| `THUMB_W` | `12` | Thumbnail width (braille columns; cell = 2×4 px). |
| `POLL` | `2` | Seconds between poller polls and popup redraws. |
| `COVER_W` / `COVER_H` | `40` / `11` | Cover art size in the popup. |

Files created in `/tmp` (safe to delete):

- `/tmp/tmux-music-line` — final line read by the bar.
- `/tmp/tmux-music-covers/` — `http://` cover-art cache.
- `/tmp/tmux-music.lock` — anti-duplicate lock for the poller.

---

## Troubleshooting

- **No song showing up**
  - Is an MPRIS player playing? (`Spotify`, Chrome with a media tab, `vlc`,
    `cmus`…). Check with:
    `gdbus call --session --dest org.freedesktop.DBus --object-path /org/freedesktop/DBus --method org.freedesktop.DBus.ListNames | grep -i mpris`
  - Do you have `python3-gi` installed? Without it, `fetch_meta` returns nothing.
  - Is the poller running? `pgrep -af 'tmux_music daemon'` (should show up after reload).

- **Text shows but no thumbnail** → `python3-pil`/`python3-pillow` is missing.

- **Thumbnail looks like boxes or spaces** → your terminal font doesn't cover
  braille. Install a Nerd Font (or similar) and check with `fc-list :charset=2800`.

- **Popup doesn't show the cover art** → `chafa` is missing (and `curl` if the
  cover is `http(s)://`).

- **The bar takes a moment the first time** → normal: the `daemon` does its
  first poll on startup; the cache fills within `POLL` seconds.

---

## How it works (summary)

1. `run-shell -b … daemon` launches the **poller** in the background.
2. Every `POLL` seconds it queries **MPRIS** over D-Bus, picks the player with
   music, downloads/resolves the cover art and converts it to **color braille**
   (tmux `#[fg=colourN]…#[default]` notation).
3. Writes the final line to `/tmp/tmux-music-line` **atomically** (tmp + mv),
   and only if it changes; uses `flock` to prevent duplicate pollers.
4. The bar's `#($HOME/.tmux_music)` just **dumps the cache** → instant.
5. `prefix + M` runs **popup** mode, which fetches the metadata and paints the
   cover art with `chafa`.