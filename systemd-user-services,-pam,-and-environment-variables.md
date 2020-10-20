# ...or, why xdg-desktop-portal-wlr doesn't work out of the box

## TL;DR

You probably need to put

```
XDG_CURRENT_DESKTOP=sway
```

into either `~/.config/environment.d/*.conf` for your local user or `/etc/environment.d/*.conf` for a system-wide fix (where `*` is a file name of your choosing). It is not enough to set that environment variable in profile or {shell}rc configs.

## First, some background

xdg-desktop-portal (xdp) is the program that keeps track of different portal implementations, their capabilities, and proxies the appropriate messages between them and other applications that use them.

xdg-desktop-portal-wlr (xdpw) is one specific portal implementation that provides screenshot and screencast implementations for wlroots compositors.

xdp looks for the environment variable `XDG_CURRENT_DESKTOP` and tries to find a corresponding portal implementation by looking at the installed `*.portal` files. Those files should all have a line that potentially matches the value of that environment variable (e.g., `UseIn=sway`). If no environment variable is present, xdp [chooses a default implementation](https://github.com/flatpak/xdg-desktop-portal/blob/9a2582d035a397efbb330c53f893d5649c1fd749/src/portal-impl.c#L179) for each interface from the [collection of all installed portals](https://github.com/flatpak/xdg-desktop-portal/blob/9a2582d035a397efbb330c53f893d5649c1fd749/src/portal-impl.c#L117). xdg needs to be able to see this environment variable in order to choose xdpw as the implementation for the screenshot and screencast interfaces, or a different portal implementation may be used instead (and will fail, often in the form of an all black screenshot or screencast, possibly showing only the cursor).

## So what is the problem then?

xdp is meant to start as a __systemd user service__. Those services are __not__ forked from your login shell and thus, don't inherit environment variables set in your `.profile`, `.{shell}_profile`, or `.{shell}rc` files. Instead, you need to use one of the configs specific to the "user service environment" as documented [here](https://www.freedesktop.org/software/systemd/man/environment.d.html). This is explained in even more detail [in the ArchWiki](https://wiki.archlinux.org/index.php/Systemd/User#Environment_variables) and [in the Gnome documentation](https://wiki.gnome.org/Initiatives/Wayland/SessionStart).

This is extra confusing, because if you try to run xdp/xdpw manually from a terminal after logging in, and you've set `XDG_CURRENT_DESKTOP` in one of the profile or rc config files, it will likely work correctly.

## That's annoying, why are user services not forked from my login shell?

It has to do with pam, and how pam is used to initialize systemd user sessions.

For example, on a default Arch Linux install, the `/etc/pam.d/login` file includes `/etc/pam.d/system-local-login`, which includes `/etc/pam.d/system-login`, which contains the lines:

```
-session   optional   pam_systemd.so
session    required   pam_env.so           user_readenv=1
```

You can find the pam.d config file documentation [here](https://man7.org/linux/man-pages/man5/pam.d.5.html), but in short, the first line invokes the pam_systemd.so module if present. One of the [documented purposes](https://www.freedesktop.org/software/systemd/man/pam_systemd.html) of that pam module is to launch "[a]n instance of the system service user<span>@</span>.service, which runs the systemd user manager instance". It also "registers user sessions with the systemd login manager systemd-logind", which automatically handles gettys. Your getty implementation (agetty on a default Arch installation) ultimately invokes `/bin/login`.

## So how should I set this environment variable?

The environment.d docs list a number of files where you can set XDG_CURRENT_DESKTOP, but those aren't your only choices. You could also set them in `/etc/environment`, `/etc/security/pam_env.conf`, or possibly `~/.pam_environment`, which are loaded by the pam module, [pam_env.so](https://man7.org/linux/man-pages/man8/pam_env.8.html). Its configuration is explained [here](https://man7.org/linux/man-pages/man5/pam_env.conf.5.html).

You could also run [`systemctl --user import-environemnt`](https://www.freedesktop.org/software/systemd/man/systemctl.html#%0A%20%20%20%20%20%20%20%20%20%20%20%20import-environment%0A%20%20%20%20%20%20%20%20%20%20%20%20VARIABLE%E2%80%A6%0A%20%20%20%20%20%20%20%20%20%20) or [`dbus-update-activation-environment --systemd --all`](https://dbus.freedesktop.org/doc/dbus-update-activation-environment.1.html) any time before xdp is started, assuming that `XDG_CURRENT_DESKTOP` is correctly set when and where that command is run. Many users `exec` one of those commands in their sway config, which seems to work.