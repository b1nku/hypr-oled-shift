# hypr-oled-shift

Whole-screen pixel shift for OLED panels on [Hyprland](https://hypr.land).

Every few minutes, the entire picture moves by one pixel, walking around a
small square. Bars, tab strips, window borders and terminal prompts never sit
on exactly the same subpixels for hours, which spreads the wear that causes
burn-in. It's the same idea as the "pixel shift" in ASUS, MSI and Samsung OLED
software on Windows, and on OLED TVs.

You won't see it move: one pixel every three minutes is below what the eye
notices. `hypr-oled-shift demo` makes an exaggerated jump so you can check it
works.

- **Whole screen**: windows, bars, lock screen, everything Hyprland draws.
- **Free when idle**: the offset changes by swapping a tiny screen shader every
  few minutes. Nothing animates, so Hyprland doesn't redraw for it.
- **Pauses for fullscreen** games and video, so they keep direct scanout.
- **Survives** config reloads, restarts and suspend. Position comes from the
  wall clock, so every position gets equal time and nothing resets to the
  centre.
- **Plays nice**: won't overwrite a screen shader you set yourself
  (unless `--force`), removes itself cleanly when stopped.
- **Works with `hyprland.conf` and `hyprland.lua`** configs.
- One Python file, standard library only.

## Install

It's a single file. Download it somewhere on your `PATH`:

```sh
curl -Lo ~/.local/bin/hypr-oled-shift https://raw.githubusercontent.com/b1nku/hypr-oled-shift/main/hypr-oled-shift
chmod +x ~/.local/bin/hypr-oled-shift
```

**Arch-based systems**, as a proper package (installs to `/usr/bin`, removable
with `pacman -R hypr-oled-shift`):

```sh
git clone https://github.com/b1nku/hypr-oled-shift
cd hypr-oled-shift/packaging/aur
makepkg -si
```

Not on the AUR yet: new AUR accounts are currently closed. If you have an AUR
account and want to submit it, `packaging/aur/` has a ready `PKGBUILD` and
`.SRCINFO`. Open an issue so we can coordinate.

Start it with Hyprland.

`hyprland.conf`:
```ini
exec-once = hypr-oled-shift
```

`hyprland.lua`:
```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("hypr-oled-shift")
end)
```

Or start it now, without logging out: `hypr-oled-shift &`

## Usage

```
hypr-oled-shift              run (what exec-once starts)
hypr-oled-shift status       is it running, current offset, next step
hypr-oled-shift demo         jump 12 px for 3 s, to see that it works
hypr-oled-shift off          stop the daemon and remove the shift

Options for run:
  -r, --radius N             max shift each way in pixels, 1–8 (default 2)
  -i, --interval MIN         minutes between steps, 1–120 (default 3)
  --no-fullscreen-pause      keep shifting in fullscreen
  --force                    replace a screen shader set by something else
  -v, --verbose              log each change
```

With the defaults the picture visits all 25 positions of a 5×5 square, one
pixel per step, in a 2.4-hour cycle. Radius and interval are in **physical**
pixels, independent of your scale factor.

## How it works

Hyprland can run a fragment shader over each monitor's final image
(`decoration:screen_shader`). hypr-oled-shift generates one shader per offset
(in `$XDG_RUNTIME_DIR/hypr-oled-shift/`) that samples the image a few pixels
away, leaving a thin black strip on the uncovered edge (unlit OLED pixels
don't wear). At each step it points `screen_shader` at the next file, via
`hyprctl keyword` or, for Lua configs, `hyprctl eval`.

It listens on Hyprland's event socket to notice fullscreen changes and config
reloads (which reset `screen_shader`), and puts the shift back within a
fraction of a second.

## Trade-offs

- **A small, constant GPU cost.** While a screen shader is set, every frame
  gets one extra full-screen pass and Hyprland redraws the whole screen
  instead of just what changed. Negligible when idle, a little extra while
  things move. Not measured yet on battery.
- **No direct scanout** while active. That's why it pauses for fullscreen.
- **One screen shader at a time.** Hyprland supports a single screen shader,
  so this can't be combined with another (blue-light filter, hyprshade, etc.).
  If one is active, hypr-oled-shift stands by until the slot is free.
- **Edge strip.** Up to `radius` pixels at the screen edge go black. With the
  default of 2 that's invisible in practice.
- **Screenshots and screen sharing don't show the shift.** Hyprland captures the
  image before the screen shader, so captures stay clean.

## Compatibility

| | Status |
|---|---|
| Hyprland 0.57 with `hyprland.lua` | tested |
| Hyprland with `hyprland.conf` | should work (uses `hyprctl keyword`); not tested yet |
| Multiple monitors | shader applies to all; each shifts by the same offset |

Reports from other setups are welcome.

## Does pixel shift prevent burn-in?

It reduces it; it doesn't make it impossible. Burn-in is uneven wear: pixels
that show the same bright thing for thousands of hours age faster than their
neighbours. Shifting blurs the hard edge of that wear over a few pixels, so it
is much harder to see. The biggest wins remain dark themes, auto-hiding bars,
lower brightness and letting the screen turn off when idle.

## License

MIT, see [LICENSE](LICENSE).
