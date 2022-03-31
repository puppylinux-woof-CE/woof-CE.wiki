# Overview

This Wayland migration effort is a huge task, and the easiest way to start is to gradually cut Puppy's X11 dependencies: for example, by migrating away from GTK+ 2 (**done**), adding support for wlr-randr instead of xrandr (**done**), adding support for setting the wallpaper using JWM or swaybg instead of ROX-Filer (**done**), making Puppy easy to use without the ROX-Filer pinboard, and so on. This is very hard to do, because 1) we need woof-CE to produce a working Puppy, at all times and 2) a complete, "proper" Puppy has a JWM/ROX-Filer desktop, making it a bad development environment.

Therefore, we attack this problem from 2 angles: the *evolutionary path* and the *revolutionary path*. 

The former is an attempt to enhance Cage, with things like support for more Wayland protocols; once Puppy loses all of its hard dependencies on X11, Cage can be modified to display floating Wayland windows with borders, and everything will (hopefully) "just work". Until then, all Wayland-capable (for example, GTK+ 3) applications running under Cage use their X11 backend. **This X-under-Wayland setup is used by [Vanilla Dpup 9.x](https://vanilla-dpup.github.io/), built from a [woof-CE fork](https://github.com/vanilla-dpup/woof-CE)**.

The latter is an attempt to reproduce something similar to the Puppy desktop using [labwc](https://github.com/johanmalm/labwc), while replacing X11 dependencies like GTK+ 2 based applications (ROX-Filer is one of them) with GTK+ 3 based alternatives, removing things like ~/.xinitrc and doing things in a more modular way (for example, a separate application that implements the panel). This revolutionary approach is simpler in some ways, but it leaves aside the big problems, like porting ROX-Filer to GTK+ 3. However, this approach makes it possible to add proper Wayland support to Puppy applications like ptheme, and build a desktop environment using building blocks like swaybg and yambar. **This "proper" Wayland setup is used by [Vanilla Dpup 10.x development builds](https://vanilla-dpup.github.io/), built from the [testing branch](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing)**.

# Revolutionary Path (labwc)

## Development Workflow

This effort happens in the [testing branch](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing).

## Current Status

![](https://i.imgur.com/MlvJnka.png)

See https://github.com/puppylinux-woof-CE/woof-CE/issues/2617 and https://github.com/puppylinux-woof-CE/woof-CE/projects/1.

**The latest features and fixes appear in [weekly Vanilla Dpup development builds](https://github.com/vanilla-dpup/unstable/releases).**

# Evolutionary Path (Cage)

## Development Workflow

This effort happens in the [testing branch](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing). **In addition, individual, low-risk fixes are cherry-picked into the [vanilladpup-9.1.x branch](https://github.com/vanilla-dpup/woof-CE/tree/vanilladpup-9.1.x) and appear on [weekly Vanilla Dpup releases](https://github.com/vanilla-dpup/releases/releases).**

## Current Status

To use Xwayland:
1. Add `cage` to `PETBUILDS`; this petbuild includes Xwayland, a patched Cage, swayidle and the `startxwayland` script
2. `xwin` will start Xwayland using `startxwayland` instead of starting X.Org using `xinit`, if:
    1. The user opted-in to Xwayland (more on that later), and
    2. Xwayland hasn't failed to start since then

Cage is a Wayland compositor that runs a single, fullscreen application. `startxwayland` uses it to run a fullscreen Xwayland, then forces all Wayland-capable applications to use their X11 backend.

The Cage+Xwayland desktop looks identical to the X.Org desktop, but there's no Xorg process:

![](https://i.imgur.com/2JLKRou.png)

Here it is, running nicely on an Asus C201 (old Chromebook with a 32-bit quad core ARMv7 SoC and 2 GB of RAM):

![](https://i.imgur.com/Nky28E3.png)

And here's Xfce, running under Xwayland:

![](https://i.imgur.com/hVubiXz.png)

Also, there's a swayidle process that starts the screensaver after inactivity.

Cage takes care of compositing: rendering is tear-free, and there's no need for a separate X11 compositor like picom.

This Cage+Xwayland setup is capable of running ancient X11 applications (for example, xfontsel), GTK+ 2 applications, GTK+ 3 applications, up-to-date browsers, DEs like KDE or Xfce (with compositing turned off), and even Steam.

However, there are [issues](https://github.com/puppylinux-woof-CE/woof-CE/projects/1), mostly around the areas of [hardware support](https://github.com/puppylinux-woof-CE/woof-CE/issues/2526), graphical glitches, [3D games](https://github.com/puppylinux-woof-CE/woof-CE/issues/2534), [CPU-intensive applications](https://github.com/puppylinux-woof-CE/woof-CE/issues/2593) and [inconsistency with X.Org](https://github.com/puppylinux-woof-CE/woof-CE/issues/2594).

**At least** for basic usage like browsing, word processing and multimedia with a single monitor and an integrated Intel GPU, the Cage+Xwayland setup should work quite well. The use of Xwayland under-the-hood should be transparent for most users, and if Xwayland fails to start, the fallback to X.Org happens automaticaly within seconds, and Xwayland is skipped next time X is started. 

## Cage Patches

The Cage package is patched pretty heavily, to fix issues and make the Xwayland session more consistent with the X.Org session: 

* Pointer constraints (pointer-constraints-unstable-v1) - https://github.com/Hjdskes/cage/pull/215
* Input device configuration through environment variables - https://github.com/Hjdskes/cage/pull/188
* Fallback to a lower display mode if the preferred mode is unsupported - https://github.com/Hjdskes/cage/pull/210 - **upstreamed**
* Support for `-e right` to simulate the monitor layout under X.Org - https://github.com/Hjdskes/cage/pull/212
* wlr-randr support - https://github.com/Hjdskes/cage/pull/213
* wlroots 0.15.0 support - https://github.com/Hjdskes/cage/pull/217 with some changes from https://github.com/Hjdskes/cage/pull/197 - **upstreamed**

**[Work is underway](https://github.com/puppylinux-woof-CE/woof-CE/issues/3005) to replace Cage with a compositor based on [dwl](https://github.com/djpohly/dwl) and patches**, with support for more protocols (specifically, the layer shell protocol), in a smaller codebase.

## How to do Stuff

### Opt in to Xwayland or return to X.Org

Go to Puppy Setup -> Graphics/Screen -> Advanced.

This button allows you to switch from Xwayland to X.Org, or vice versa:

![](https://i.imgur.com/b9r25Q2.png)

When using Xwayland, /var/local/xwin_enable_xwayland exists. If Xwayland fails to start, xwin deletes this file (and starts X.Org next time).

### Change Mouse/Touchpad Settings

Go to Puppy Setup -> Mouse/Keyboard -> Pointer Properties:

![](https://i.imgur.com/BPpppmb.png)

The settings are saved in ~/.Xwaylandrc. `startxwayland` reads this configuration file, and passes the settings to Cage using environment variables.

## Limitations

### Missing Functionality

Things like `xgamma` and Redshift don't do anything, and need to be replaced with Wayland equivalents.

However, Cage has limited support for the required Wayland protocols, so some Wayland equivalents don't work either.

### Configuration Inconsistency

Display, keyboard, etc' settings are saved in /etc/X11/xorg.conf when using X.Org, and in ~/.Xwaylandrc when using Xwayland.

If xorg.conf exists while the user uses Xwayland, or ~/.Xwaylandrc exists while the user uses X.Org, then the settings are kept in sync: `xkbconfigmanager` modifies both configuration files, when both exist. However, xorg.conf is created by xorgwizard, only if using X.Org, to avoid extra delay before Xwayland is started. Therefore, if the user uses Xwayland exclusively, then switches to X.Org, the settings in xorg.conf don't match those in ~/.Xwaylandrc and the user must run `xkbconfigmanager` again.

In addition, the configurable mouse and touchpad settings are different between Xwayland and X.Org, so `input-wizard` saves the settings only for the currently selected X server.