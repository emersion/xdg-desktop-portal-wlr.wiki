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
requires a special build flag `RTC_USE_PIPEWIRE=true`
in order to be included. Some distros build their browsers with this
flag and some do not.

No matter what browser you are using, the WebRTC code will check that the
environment variable `XDG_SESSION_TYPE=wayland` is set
in order to use xdg-desktop-portal. It is set automatically when recent
versions of `wlroots` and `systemd` are in use.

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
      <td rowspan=4>Arch</td>
      <td>
        <a href='https://www.archlinux.org/packages/extra/x86_64/chromium/'>
          chromium
          </a>
      </td>
      <td>Yes</td>
      <td>
        Tested version 81.0.4044.122, requires a feature toggle set in
        chrome://flags search for pipewire to find it. Requires libpipewire02 installed.
        If the screen capture appears blank, install pipewire-media-session
        (<a href="https://wiki.archlinux.org/index.php/PipeWire#WebRTC_screen_sharing">ArchWiki</a>).
      </td>
    </tr>
    <tr>
      <td>
        <a href='https://aur.archlinux.org/packages/firefox-wayland-hg/'>
          firefox-wayland-hg
        </a>
      </td>
      <td>Yes</td>
      <td>
        Minimal patch against hg trunk. Daily builds available from <a href='https://lonewolf.pedrohlc.com/chaotic-aur'>chaotic-aur</a>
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
      <td>Yes</td>
      <td>
        Works out of the box since package version 84.0-1.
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
      <td>Yes</td>
      <td></td>
    </tr>
    <tr>
      <td rowspan=2>Fedora</td>
      <td>
        <a href='https://src.fedoraproject.org/rpms/chromium'>
          chromium
        </a>
      </td>
      <td>Yes</td>
      <td><a href="https://src.fedoraproject.org/rpms/chromium/blob/master/f/chromium.spec#_1004">Build Flag</a></td>
    </tr>
    <tr>
      <td>
        <a href='https://src.fedoraproject.org/rpms/firefox'>
          firefox
        </a>
      </td>
      <td>Yes</td>
      <td><a href="https://src.fedoraproject.org/rpms/firefox/blob/master/f/firefox-pipewire-0-3.patch">Pipewire 0.3 Patch</a></td>
    </tr>
    <tr>
      <td rowspan=2>Gentoo</td>
      <td><a href='https://packages.gentoo.org/packages/www-client/firefox'>firefox</td>
      <td>Yes</td>
      <td>
        Tested using:
        <ul>
          <li>media-video/pipewire-0.3.6</li>
          <li>sys-apps/xdg-desktop-portal-1.7.2[screencast]</li>
          <li>gui-libs/xdg-desktop-portal-wlr-9999</li>
          <li>gui-wm/sway-1.4-r2</li>
          <li>www-client/firefox-78.0.2[screencast]</li>
        </ul>
        Use xdp-screen-cast.py to make sure that xdg-desktop-portal and xdg-desktop-portal-wlr are running and work.<br>
        Requires the "screencast" USE-flag to be set for Firefox, which is still masked:<br>
        <code>
          mkdir -p /etc/portage/profile/package.use.mask && echo 'www-client/firefox -screencast' >> /etc/portage/profile/package.use.mask/firefox
        </code>
        <br><br>
        <code>mkdir -p /etc/portage/package.use && echo 'www-client/firefox screencast' >> /etc/portage/package.use/firefox</code>
      </td>
    </tr>
    <tr>
      <td><a href='https://packages.gentoo.org/packages/www-client/chromium'>chromium</td>
      <td>Partial</td>
      <td>
        Tested using:
        <ul>
          <li><a href="https://packages.gentoo.org/packages/media-video/pipewire">media-video/pipewire-0.2.7</a></li>
        </ul>
        Gentoo does not enable any Pipewire support in its Chromium package by default but the user can enable it themselves by setting <code>EXTRA_GN='rtc_use_pipewire=true'</code> via portage's package.env. Chromium is only compatible with media-video/pipewire:0/0.2 which cannot be co-installed with media-video/pipewire:0/0.3.
      </td>
    </tr>
    <tr>
      <td rowspan=2>OpenSuse (Tumbleweed)</td>
      <td>
        <a href='https://build.opensuse.org/package/show/openSUSE:Factory/chromium'>
          chromium
        </a>
      </td>
      <td>Yes</td>
      <td>
        <a href="https://build.opensuse.org/package/view_file/openSUSE:Factory/chromium/build-with-pipewire-0.3.patch?expand=1">Pipewire 0.3 Patch</a>
        <br>
        A <code>libpipewire0_2</code> package containing the Pipewire 0.2 client library is also available, so that binaries like Chrome and Electron apps that can't be patched to use Pipewire 0.3 can still work.
      </td>
    </tr>
    <tr>
      <td>
        <a href='https://build.opensuse.org/package/show/openSUSE:Factory/MozillaFirefox'>
          firefox
        </a>
      </td>
      <td>Yes</td>
      <td>
        <a href="https://build.opensuse.org/package/view_file/openSUSE:Factory/MozillaFirefox/mozilla-pipewire-0-3.patch?expand=1">Pipewire 0.3 Patch</a>
      </td>
    </tr>
    <tr>
      <td rowspan=2>Debian</td>
      <td>
        <a href='https://salsa.debian.org/chromium-team/chromium/'>
          chromium
        </a>
      </td>
      <td>Not yet</td>
      <td>Debian now ships pipewire 0.3 in unstable, meaning only a patch to Chromium is required. <a href='https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=954824'>Relevant issue</a></td>
    </tr>
    <tr>
      <td>
        <a href='https://salsa.debian.org/mozilla-team/firefox'>
          firefox
        </a>
      </td>
      <td>Yes</td>
      <td>Works out of the box since package version 84.0-1.</td>
    </tr>
    <tr>
      <td rowspan=2>Ubuntu 20.04</td>
      <td>
        <a href='https://salsa.debian.org/chromium-team/chromium/'>
          chromium
        </a>
      </td>
      <td>Untested</td>
      <td></td>
    </tr>
    <tr>
      <td>
        <a href='https://salsa.debian.org/mozilla-team/firefox'>
          firefox
        </a>
      </td>
      <td>Yes</td>
      <td>Ubuntu lacks support for a lot of the needed libraries. The available <code>xdg-portal-desktop</code> is not compiled with screencast support, there is no <code>xdg-desktop-portal-wlr</code> and only pipewire 0.2 is available but if the libraries are compiled manually, firefox works out of the box since package version 84.0-1.</td>
    </tr>
  </tbody>
</table>

### Electron

https://github.com/electron/electron/pull/26022 has landed which means
wayland support is now included in Electron 12! However, you might still
need to use `--enable-features=UseOzonePlatform --ozone-platform=wayland`
when running electron to take advantage of this.

For pipewire support, the `--enable-features=WebRTCPipeWireCapturer` flag
will also be required on Electron until that flag is removed from Chromium
upstream. Many closed source Electron apps (MS VSCode, MS Teams, Slack, etc.)
still may not be built using a new enough version of Electron or the correct
flags for this feature (or wayland support in general) to work out of the box.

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