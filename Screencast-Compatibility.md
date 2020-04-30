This guide contains information on applications compatible with
xdg-desktop-portal-wlr. If screencasting works for you in some applications,
but not others, please review this guide.

## WebRTC (a.k.a. Firefox/Chromium)

WebRTC is a protocol and specification for real-time communication,
but it is also a shared codebase and a set of APIs used by Firefox and
Chromium to provide screen capture and casting functionality. You can
test this functionality using the [getUserMedia Test Page] over on
Mozilla's GitHub.

WebRTC contains support for xdg-desktop-portal based screen casting, but
requires a special build flag ```RTC_USE_PIPEWIRE=true```
in order to be included. Some distros build their browsers with this
flag and some do not.

No matter what browser you are using, the WebRTC code will check that the
environment variable  ```XDG_SESSION_TYPE=wayland``` is set
in order to function.

Additionally, there is a compatibility issue related to pixelformats that
currently requires the flag ```-p BGRx``` to be added to xdg-desktop-portal-wlr
in order to get WebRTC to correctly negotiate a pipewire stream. Support for
additional pixel formats in WebRTC will fix this issue, but we are also
discussing being more liberal about the formats we claim. You can read more
about that [here](https://github.com/emersion/xdg-desktop-portal-wlr/issues/23).
For now, read this [answer about flags] in the FAQ to see how to properly run
xdpw using this or other CLI options.

### Browsers

<table>
  <thead>
    <th>OS</th>
    <th>Package Name</th>
    <th>Supported?</th>
    <th>Notes</th>
  </thead>
  <tbody>
    <tr>
      <td rowspan=3>Arch</td>
      <td>
        <a href='https://www.archlinux.org/packages/extra/x86_64/chromium/'>
          chromium
          </a>
      </td>
      <td>Yes</td>
      <td>
        Tested version 81.0.4044.122, requires a feature toggle set in
        chrome://flags search for pipewire to find it
      </td>
    </tr>
    <tr>
      <td>
        <a href='https://aur.archlinux.org/packages/fedora-firefox-wayland-bin/'>
          fedora-firefox-wayland-bin
        </a>
      </td>
      <td>Yes</td>
      <td>
        Tested version 75.0, Present in AUR only, takes the binary Firefox
        package from Fedora and repacks it for Arch
      </td>
    </tr>
    <tr>
      <td>
        <a href='https://www.archlinux.org/packages/extra/x86_64/firefox/'>
          firefox
        </a>
      </td>
      <td>No</td>
      <td>
        Minimally patches upstream Firefox, doesn't have the correct build
        flags due to
        <a href='https://bugzilla.mozilla.org/show_bug.cgi?id=1430775'>
          this upstream issue
        </a>
      </td>
    </tr>
    <tr>
      <td rowspan=2>Alpine</td>
      <td>
        <a href='https://pkgs.alpinelinux.org/package/edge/community/x86_64/chromium'>
          chromium
        </a>
      </td>
      <td>No</td>
      <td>APKBUILD doesn't contain RTC_USE_PIPEWIRE=true flag</td>
    </tr>
    <tr>
      <td>
        <a href='https://pkgs.alpinelinux.org/package/edge/community/x86_64/firefox'>
          firefox
        </a>
      </td>
      <td>No</td>
      <td>Appropriate patching has not been done to enable pipewire support</td>
    </tr>
    <tr>
      <td>Debian (Buster)</td>
      <td>
        <a href='https://packages.debian.org/buster/chromium'>
          chromium
        </a>
      </td>
      <td>No</td>
      <td><a href="https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=954824&trim=no&boring=yes">#954824</a></td>
    </tr>
  </tbody>
</table>

### Electron

While Electron is built based on chromium, it does not build with the
```RTC_USE_PIPEWIRE=true``` flag set, so it currently does not work
on any distro that we are aware of. There is an effort to build
electron-ozone based on chromium-ozone, which will be a Wayland-native
version of electron. The most recent builds of electron-ozone
[include this flag](https://github.com/electron/electron/issues/10915#issuecomment-614544263)
, but they are currently very unstable and will not be usable for most
mainstream Electron apps (VSCode, MS Teams, Slack, etc.)

## obs-xdg-portal

source: https://gitlab.gnome.org/feaneron/obs-xdg-portal/

xdg-desktop-portal-wlr should be perfectly compatible with obs-xdg-portal,
but you should probably be using the [wlrobs] plugin instead. If you get
errors regarding cursor modes, it is likely that you are not letting
xdg-desktop-portal-wlr start automatically, or you are not starting it
correctly with
```/usr/lib/xdg-desktop-portal -r & /usr/lib/xdg-desktop-portal-wlr```

## gnome-network-displays

source: https://github.com/benzea/gnome-network-displays

Unknown, needs testing.

## xdp+gstreamer python script

source: https://gitlab.gnome.org/snippets/19

This is probably the simplest/most minimal test to ensure that
xdg-desktop-portal-wlr screencasting is working correctly. If you're having
issues elsewhere, try this first.

[getUserMedia Test Page]: https://mozilla.github.io/webrtc-landing/gum_test.html
[answer about flags]: https://github.com/emersion/xdg-desktop-portal-wlr/wiki/FAQ#but-i-need-to-use-a-cli-flag-why-cant-i-just-run-xdpw-directly
[wlrobs]: https://hg.sr.ht/~scoopta/wlrobs