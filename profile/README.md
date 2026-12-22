# Hexmoss

Hexmoss is the organization behind the Meridian Wayland desktop for Linux, its Rust toolkit crates, and standalone Linux desktop applications. Meridian combines a Vulkan compositor, shell, login and lock screens, keyring, portals, settings, and GUI toolkit so windows, shadows, glass surfaces, and motion behave consistently across the session.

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

- [firefox-meridian](https://github.com/hexmoss-dev/firefox-meridian): Meridian token theme and window controls for Firefox.

## Installing on Fedora

Packages are built in the [`sachesi/meridian`](https://copr.fedorainfracloud.org/coprs/sachesi/meridian/) Copr repository:

```sh
sudo dnf copr enable sachesi/meridian
sudo dnf install meridian spiral agora caret locus frame pulse reel chord blink
```

## Documentation

Meridian documentation covers the [user guide](https://github.com/hexmoss-dev/meridian/tree/main/docs/guide), the [toolkit book](https://github.com/hexmoss-dev/meridian/tree/main/docs/toolkit-book), and the [Human Interface Guidelines](https://github.com/hexmoss-dev/meridian/tree/main/docs/hig). The toolkit crates are published on [crates.io (`meridian-toolkit`)](https://crates.io/crates/meridian-toolkit).
