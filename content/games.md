---
title: Games (and fixes)
lastmod: 2026-12-02 09:02:05
---

## gamescope

gamescope is a Wayland compositor that fixes many problems with games running
in a normal desktop. It lets games run in fullscreen environment without ever
losing focus, while appearing like a normal window in the host desktop.

To run it with MangoHud enabled, use the `--mangoapp` option. Ensure the
`mangoapp` binary is accessible first.

Other useful command-line options are:

* `-f` to run with fullscreen by default.
* `-w`, `-h` to set the nested game's width and height (if the game runs at a
lower resolution).
* `-W`, `-H` to set the host desktop window dimensions (if the host
compositor doesn't scale windows).

For any fixes below that use gamescope, any of the above options are implied
and are on a case-by-case basis.

## Terraria

Terraria runs natively, however as an X window, with SDL2, by default. We can
force it to use SDL3, and run natively under Wayland with the following command
line:

```
STEAM_COMPAT_RUNTIME_SDL3=1 SDL_VIDEO_DRIVER=wayland SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0 %command%
```

Fixes: fullscreen toggling not respecting real window size, lagginess after <=1
hour of play, resizing causing graphical glitchiness, focus loss causing the
window to minimize.

### Fallout: New Vegas

Fallout: New Vegas runs under Proton. It crashes without forcing Proton to use
WineD3D. Afterwards, under normal circumstances, it behaves terribly in a
desktop; we can fix all of its issues by running it in gamescope like so:

```
PROTON_USE_WINED3D=1 gamescope -- %command%
```

Fixes: crashing at start, fullscreen toggling causing window to flicker and
eventually not respond.

## Here Comes Niko!

Here Comes Niko! runs under Proton. Running it under gamescope tames it to
respect the host desktop:

```
gamescope -- %command%
```

Fixes: flickering when running at non-native resolution, compositor fullscreen
requests being ignored, general performance issues.

## Postal 2

Postal 2 runs natively, but does require gamescope to function properly. It
crashes at startup otherwise:

```
gamescope -- %command%
```

Fixes: crashing at startup.

## South Park: The Stick of Truth

South Park: The Stick of Truth has the same symptoms as Fallout: New Vegas.
gamescope, again, fixes these:

```
PROTON_USE_WINED3D=1 gamescope -- %command%
```

Fixes: crashing at start, fullscreen toggling causing window to flicker and
eventually not respond.
