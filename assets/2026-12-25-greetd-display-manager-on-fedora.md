+++
title = 'greetd display manager on Fedora'
+++

## Introduction

Merry Christmas! I've been using Fedora on my primary desktop for some time
now, and it's been great. Sway will never fail me. On my previous setup, I
never used a display manager, but I thought I'd try something different. I'm
using [greetd], with [gtkgreet] as the greeter. I'll explain how I did it.

## Installation

greetd and gtkgreet are available in the main Fedora repository, so it's as
easy as `dnf install`!

```
dnf install greetd gtkgreet
```

## Configuration

greetd is configured with a TOML file at `/etc/greetd/config.toml`; it's quite
a flexible tool, so this can deviate a bit. I've set it up so it runs on the
first VT and to run Sway with a custom configuration to launch the greeter:

```
[terminal]
vt = 1
switch = false

[default_session]
command = "sway --config /etc/greetd/sway-config"
user = "greetd"
```

The `terminal.switch = false` is so I can switch VTs, since it would switch me
back to greetd otherwise.

More information can be found at the [greetd wiki].

---

Now, for what goes in that Sway config; it just runs gtkgreet and allows the
user to spawn `swaynag` to have power options:

```
set $mod Mod4
exec "gtkgreet -l -s /etc/greetd/gtkgreet.css; swaymsg exit"
bindsym $mod+Shift+e exec swaynag \
    -t warning \
    -m "What do you want to do?" \
    -B "Power off" "systemctl poweroff" \
    -B "Reboot" "systemctl reboot"
include /etc/sway/config.d/*
```

gtkgreet can be styled using [GTK-flavored] CSS, using UI elements as tag
identifiers. I've set it up so the widgets have a rounded background, and the
main window has a background of my choosing, darkened with a blend mode:

```
window {
  background-size: cover;
  background-position: center;
  background-image: url('/usr/share/backgrounds/default.jpg');
  background-color: rgb(102, 102, 102);
  background-blend-mode: multiply;
}

box#window {
  padding: 4.5em;
  background-color: rgba(27, 27, 27, 0.75);
  border-radius: 1.5em;
  /* hack to make the width of the box smaller, otherwise the clock widget
  expands to the width of the whole window */
  margin: 0 38em;
}
```

![Preview][preview]

---

[greetd]: https://git.sr.ht/~kennylevinsen/greetd
[gtkgreet]: https://git.sr.ht/~kennylevinsen/gtkgreet
[greetd wiki]: https://man.sr.ht/~kennylevinsen/greetd/
[GTK-flavored]: https://docs.gtk.org/gtk3/css-overview.html
[preview]: preview.png
