# ...or, why xdg-desktop-portal-wlr doesn't work out of the box

## TL;DR

You probably want to put

```
exec "systemctl --user import-environment WAYLAND_DISPLAY XDG_CURRENT_DESKTOP"
```

at the bottom of your sway config (or another compositor's equivalent), assuming the compositor itself is launched with `XDG_CURRENT_DESKTOP` set. Our suggestion is to launch your compositor with a wrapper script that sets this variable and any others specific to sway/wayland. Alternative approaches are discussed below. There is also a step-by-step [troubleshooting guide](https://github.com/emersion/xdg-desktop-portal-wlr/wiki/%22It-doesn't-work%22-Troubleshooting-Checklist) if you don't care about the details.

## First, some background

xdg-desktop-portal (xdp) is the program that keeps track of different portal implementations, their capabilities, and proxies the appropriate messages between them and other applications that use them.

xdg-desktop-portal-wlr (xdpw) is one specific portal implementation that provides screenshot and screencast implementations for wlroots compositors.

xdp looks for the environment variable `XDG_CURRENT_DESKTOP` and tries to find a corresponding portal implementation by looking at the installed `*.portal` files. Those files should all have a line that potentially matches the value of that environment variable (e.g., `UseIn=sway`). If no environment variable is present, xdp [chooses a default implementation](https://github.com/flatpak/xdg-desktop-portal/blob/9a2582d035a397efbb330c53f893d5649c1fd749/src/portal-impl.c#L179) for each interface from the [collection of all installed portals](https://github.com/flatpak/xdg-desktop-portal/blob/9a2582d035a397efbb330c53f893d5649c1fd749/src/portal-impl.c#L117). xdp needs to be able to see this environment variable in order to choose xdpw as the implementation for the screenshot and screencast interfaces, or a different portal implementation may be used instead (and will fail, often in the form of an all black screenshot or screencast, possibly showing only the cursor).

## So what is the problem then?

xdp is meant to start via __dbus activation__ where the dbus-daemon runs the service or, if systemd is used, activates the service as a __systemd user session service__. Those services are __not__ forked from your login shell and thus, don't inherit environment variables set in your `.profile`, `.{shell}_profile`, or `.{shell}rc` files.

Instead, if using systemd, you are advised to use one of the configs specific to the "user service environment" as documented [here](https://www.freedesktop.org/software/systemd/man/environment.d.html). This is explained in even more detail [in the ArchWiki](https://wiki.archlinux.org/index.php/Systemd/User#Environment_variables) and [in the Gnome documentation](https://wiki.gnome.org/Initiatives/Wayland/SessionStart).

If you aren't using systemd but you are relying on d-bus activation, you should read up on [dbus-launch](https://dbus.freedesktop.org/doc/dbus-launch.1.html), find out where it is being invoked, and look into setting the environment variables you need there. 

This is extra confusing, because if you try to run xdp/xdpw manually from a terminal after logging in, and you've set `XDG_CURRENT_DESKTOP` in one of the profile or rc config files, it will likely work correctly.

## That's annoying, why are user services not forked from my login shell?

It has to do with pam, and how pam is used to initialize systemd user sessions.

For example, on a default Arch Linux install, the `/etc/pam.d/login` file includes `/etc/pam.d/system-local-login`, which includes `/etc/pam.d/system-login`, which contains the lines:

```
-session   optional   pam_systemd.so
session    required   pam_env.so           user_readenv=1
```

You can find the pam.d config file documentation [here](https://man7.org/linux/man-pages/man5/pam.d.5.html), but in short, the first line invokes the pam_systemd.so module if present. One of the [documented purposes](https://www.freedesktop.org/software/systemd/man/pam_systemd.html) of that pam module is to launch "[a]n instance of the system service user<span>@</span>.service, which runs the systemd user manager instance". It also "registers user sessions with the systemd login manager systemd-logind", which automatically handles gettys. Your getty implementation (agetty on a default Arch installation) ultimately invokes `/bin/login`. The systemd user session is also the parent of the dbus-daemon "session" process that handles dbus-activation.

## So how should I set this environment variable?

The environment.d docs list a number of files where you can set XDG_CURRENT_DESKTOP if you are using systemd, but those aren't your only choices. You could also set them in `/etc/environment`, `/etc/security/pam_env.conf`, or possibly `~/.pam_environment`, which are loaded by the pam module, [pam_env.so](https://man7.org/linux/man-pages/man8/pam_env.8.html). Its configuration is explained [here](https://man7.org/linux/man-pages/man5/pam_env.conf.5.html). These options set environment variables either user or system-wide, even when you aren't using sway, which may not be desirable.

The recommended approach is to run [`systemctl --user import-environment`](https://www.freedesktop.org/software/systemd/man/systemctl.html#%0A%20%20%20%20%20%20%20%20%20%20%20%20import-environment%0A%20%20%20%20%20%20%20%20%20%20%20%20VARIABLE%E2%80%A6%0A%20%20%20%20%20%20%20%20%20%20) if using systemd, or [`dbus-update-activation-environment --all`](https://dbus.freedesktop.org/doc/dbus-update-activation-environment.1.html) if you aren't, any time before xdp is started, assuming that `XDG_CURRENT_DESKTOP` is correctly set when and where that command is run. Many users `exec` one of those commands in their compositor config, which seems to work nicely. This has the added benefit of being specific to your compositor, as you can set XDG_CURRENT_DESKTOP in a wrapper script that starts your compositor instead of in a user or system-wide config. This is desirable if you are also running X or other Wayland compositors where `XDG_CURRENT_DESKTOP=sway` doesn't make sense.