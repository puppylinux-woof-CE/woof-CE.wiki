# Overview

This Wayland migration effort is a huge task, and the easiest way to start is to gradually cut Puppy's X11 dependencies: for example, by migrating away from GTK+ 2 (**done**), adding support for wlr-randr instead of xrandr (**done**), adding support for setting the wallpaper using JWM or swaybg instead of ROX-Filer (**done**), making Puppy easy to use without the ROX-Filer pinboard, and so on. This is very hard to do, because 1) we need woof-CE to produce a working Puppy, at all times and 2) a complete, "proper" Puppy has a JWM/ROX-Filer desktop, making it a bad development environment.

Therefore, we attack this problem from 2 angles: the *evolutionary path* and the *revolutionary path*. 

The former is an attempt to enhance ~~Cage~~ dwl, with things like support for more Wayland protocols; once Puppy loses all of its hard dependencies on X11, ~~Cage~~ dwl can be modified to display floating Wayland windows with borders, and everything will (hopefully) "just work". Until then, all Wayland-capable (for example, GTK+ 3) applications running under ~~Cage~~ dwl use their X11 backend.

The latter is an attempt to reproduce something similar to the Puppy desktop using [labwc](https://github.com/johanmalm/labwc), while replacing X11 dependencies like GTK+ 2 based applications (ROX-Filer is one of them) with GTK+ 3 based alternatives, removing things like ~/.xinitrc and doing things in a more modular way (for example, a separate application that implements the panel). This revolutionary approach is simpler in some ways, but it leaves aside the big problems, like porting ROX-Filer to GTK+ 3. However, this approach makes it possible to add proper Wayland support to Puppy applications like ptheme, and build a desktop environment using building blocks like swaybg and yambar.

# Revolutionary Path (labwc)

## Development Workflow

This effort happens in the [testing branch](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing).

The debian/sid64 build configuration uses labwc.

## Current Status

![](https://i.imgur.com/MlvJnka.png)

See https://github.com/puppylinux-woof-CE/woof-CE/issues/2617 and https://github.com/puppylinux-woof-CE/woof-CE/projects/1.

# Evolutionary Path (dwl)

## Development Workflow

This effort happens in the [testing branch](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing).

It has three goals:
1) Prevent Puppy from disappearing once X.Org is abandoned, by allowing the same JWM and ROX-Filer based desktop environment to run on top of a modern base (Xwayland, etc') - **traditional Puppy, but without X.Org** and with _some_ advantages of switching to Wayland
2) Reduce Puppy's hard dependency on legacy stuff like GTK+ 2 (which doesn't support Wayland) and rxvt-unicode, to make it more future-proof, faster (more GPU acceleration, less Xwayland overhead) and lighter (more use of shared memory and unification of the window manager and the compositor into one component)
3) Provide a "pure Wayland Puppy" [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product) free from GTK+ 2, X.Org, aufs and other sources of technical debt, which takes full advantage of the Wayland ecosystem, supports legacy applications via Xwayland **and doesn't use Xwayland at all by default**

The debian/bookworm64 build configurations includes dwl, in two flavors. The first (the default one) runs dwl in "Xwayland mode" and looks like a traditional Puppy, while the second flavor runs dwl in "pure Wayland mode" and provides a minimalistic Wayland desktop with tiled windows.

## Current Status

To run JWM under Xwayland, add `dwl-kiosk` to `PETBUILDS`; this petbuild includes a patched dwl and the `startdwl` script.

`dwl-kiosk -k` is a Wayland compositor that runs a single, fullscreen application. `startdwl` uses it to run a fullscreen Xwayland, then ~/.dwlinitrc forces all Wayland-capable applications to use their X11 backend. Applications that insist on using Wayland (like mpv) float above the X desktop, and can be interacted with: it's the compositor and not JWM that manages them.

The Xwayland desktop looks identical to the X.Org desktop, but there's no Xorg process:

![](https://i.imgur.com/2JLKRou.png)

Here it is, running nicely on an Asus C201 (old Chromebook with a 32-bit quad core ARMv7 SoC and 2 GB of RAM):

![](https://i.imgur.com/Nky28E3.png)

And here's Xfce, running under Xwayland:

![](https://i.imgur.com/hVubiXz.png)

Also, there's a swayidle process that starts the screensaver after inactivity.

~~Cage~~ dwl takes care of compositing: rendering is tear-free, and there's no need for a separate X11 compositor like picom.

This Xwayland setup is capable of running ancient X11 applications (for example, xfontsel), GTK+ 2 applications, GTK+ 3 applications, up-to-date browsers, DEs like KDE or Xfce (with compositing turned off), and even Steam.

However, there are [issues](https://github.com/puppylinux-woof-CE/woof-CE/projects/1), mostly around the areas of [hardware support](https://github.com/puppylinux-woof-CE/woof-CE/issues/2526), graphical glitches, [3D games](https://github.com/puppylinux-woof-CE/woof-CE/issues/2534), [CPU-intensive applications](https://github.com/puppylinux-woof-CE/woof-CE/issues/2593) and [inconsistency with X.Org](https://github.com/puppylinux-woof-CE/woof-CE/issues/2594). In addition, this is an "unnatural" way to run the X server: for the compositor, Xwayland is one large window, maximized across all monitors, and they may have different scaling factors or different refresh rates.

**At least** for basic usage like browsing, word processing and multimedia with a single monitor and an integrated Intel GPU, the Xwayland setup should work quite well. The use of Xwayland under-the-hood should be transparent for most users.

## dwl Patches

dwl is patched pretty heavily, to fix issues and make the Xwayland session more consistent with the X.Org session: 

See https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-code/rootfs-petbuilds/dwl-kiosk.

## How to do Stuff

### Activate "Pure Wayland" Mode

By default, `startdwl` runs dwl in "kisok" mode, starts a fullscreen Xwayland window and runs JWM inside this window, then forces all applications to talk to the X server. The result is a traditional Puppy desktop, although it sits on top of a Wayland compositor. It also supports native Wayland applications, including SDL games, and they float above the Xwayland window. This setup brings some advantages of using Wayland (like CPU-accelerated compositing) to Puppy's traditional desktop, but it's not the "best of both worlds", because it has limitations and consumes slightly more RAM compared to X.Org.

To switch to "pure Wayland" mode, set `GDK_BACKEND=wayland` in ~/.dwlrc. This will start swaybg, start yambar and make all Wayland-capable applications (pretty much everything except ancient applications that use GTK+ 2) use their Wayland backend. This mode is lighter than X.Org and Xwayland is started on-demand, if a legacy application needs this compatibility layer. However, dwl is a tiling compositor (equivalent to dwm) and it's very different from JWM.

## Limitations

### Missing Functionality

Things like `xgamma` and Redshift don't do anything, and need to be replaced with Wayland equivalents.

However, dwl has limited support for the required Wayland protocols, so some Wayland equivalents don't work either.