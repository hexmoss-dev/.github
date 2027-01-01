Hexmoss builds the Meridian Wayland desktop for Linux, its Rust toolkit crates, and standalone desktop applications. Meridian combines a Vulkan compositor, shell, login and lock screens, keyring, portals, settings, and GUI toolkit so windows, shadows, glass surfaces, and motion behave consistently across the session.

[Website](https://meridian.hexmoss.org) ·
[Gallery](https://meridian.hexmoss.org/gallery/) ·
[Guide](https://meridian.hexmoss.org/docs/) ·
[Human Interface Guidelines](https://meridian.hexmoss.org/hig/) ·
[Toolkit Book](https://meridian.hexmoss.org/toolkit-book/)

## Repositories

| Repository | Description |
| --- | --- |
| [meridian](https://github.com/hexmoss-dev/meridian) | Compositor, shell, login and lock screens, keyring, portals, settings, and toolkit crates |
| [spiral](https://github.com/hexmoss-dev/spiral) | File manager, desktop icons, and FileChooser portal backend |
| [agora](https://github.com/hexmoss-dev/agora) | Software manager unifying Flatpak applications and native distribution packages |
| [caret](https://github.com/hexmoss-dev/caret) | GPU-rendered terminal with persistent background sessions |
| [locus](https://github.com/hexmoss-dev/locus) | System monitor for processes, services, startup apps, and hardware performance |
| [frame](https://github.com/hexmoss-dev/frame) | Picture viewer with sandboxed decoding, EXIF rotation, and details sidebar |
| [pulse](https://github.com/hexmoss-dev/pulse) | Audio player with PipeWire output, waveform seeking, spectrum display, and queue |
| [reel](https://github.com/hexmoss-dev/reel) | Video player with GPU decoding, streaming, subtitles, and MPRIS2 controls |
| [chord](https://github.com/hexmoss-dev/chord) | Text editor with tabs, syntax highlighting, and live regular-expression search |
| [blink](https://github.com/hexmoss-dev/blink) | Markdown editor with live preview, typeset math, folder sidebar, and HTML/PDF export |
| [tally](https://github.com/hexmoss-dev/tally) | Calculator with exact base-10 arithmetic, live preview, and calculation history |

- [firefox-meridian](https://github.com/hexmoss-dev/firefox-meridian): Meridian token theme and window controls for Firefox.

## Installing

### Fedora

Packages for Fedora 44, 45, and Rawhide are built in the [`sachesi/meridian`](https://copr.fedorainfracloud.org/coprs/sachesi/meridian/) Copr repository:

```sh
sudo dnf copr enable sachesi/meridian
sudo dnf install meridian
```

Installing `meridian` pulls in the recommended companion applications (`spiral`, `agora`, `caret`, `locus`, `frame`, `pulse`, `reel`, `chord`, `blink`, and `tally`). Add `meridian-dm` to install the display manager.

### openSUSE

Packages for openSUSE Tumbleweed and Slowroll are built in the [`home:sachesi:meridian`](https://build.opensuse.org/project/show/home:sachesi:meridian) OBS project (replace `openSUSE_Tumbleweed` with `openSUSE_Slowroll` for Slowroll, or `openSUSE_Factory_ARM` on `aarch64`):

```sh
sudo zypper addrepo https://download.opensuse.org/repositories/home:/sachesi:/meridian/openSUSE_Tumbleweed/home:sachesi:meridian.repo
sudo zypper refresh
sudo zypper install meridian
```

### Arch Linux

Packages are published on the AUR under [`meridian-desktop`](https://aur.archlinux.org/pkgbase/meridian-desktop) (`meridian-desktop`, `meridian-dm`, and `meridian-stream`):

```sh
git clone https://aur.archlinux.org/meridian-desktop.git
cd meridian-desktop
makepkg -si
```

Companion applications are published on the AUR under `meridian-*` names: `meridian-spiral`, `meridian-agora`, `meridian-caret`, `meridian-locus`, `meridian-frame`, `meridian-pulse`, `meridian-reel`, `meridian-chord`, `meridian-blink`, and `meridian-tally`.

## Documentation

Online documentation at [meridian.hexmoss.org](https://meridian.hexmoss.org) covers the [user guide](https://meridian.hexmoss.org/docs/), the [Human Interface Guidelines](https://meridian.hexmoss.org/hig/), the [Toolkit Book](https://meridian.hexmoss.org/toolkit-book/), and the [gallery](https://meridian.hexmoss.org/gallery/). The toolkit crates are published on [crates.io (`meridian-toolkit`)](https://crates.io/crates/meridian-toolkit) with API documentation on [docs.rs](https://docs.rs/meridian-toolkit).
