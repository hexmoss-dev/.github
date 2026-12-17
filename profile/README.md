<p align="left">
  <img src="https://raw.githubusercontent.com/meridian-de/meridian/main/data/icons/apps/meridian.svg" width="72" alt="Meridian">
</p>

# Meridian

Meridian is a complete Wayland desktop for Linux written in Rust: a Vulkan compositor, shell, login and lock screens, keyring, portals, settings app, and GUI toolkit built in one piece so windows, shadows, glass surfaces, and motion behave the same way across the session.

## Repositories

| Repository | Description |
| --- | --- |
| [meridian](https://github.com/meridian-de/meridian) | Compositor, shell, login and lock screens, keyring, portals, settings, and toolkit crates |
| [spiral](https://github.com/meridian-de/spiral) | File manager, desktop icons, and FileChooser portal backend |
| [caret](https://github.com/meridian-de/caret) | GPU-rendered terminal with persistent background sessions |
| [locus](https://github.com/meridian-de/locus) | System monitor for processes, services, startup apps, and hardware performance |
| [frame](https://github.com/meridian-de/frame) | Picture viewer with sandboxed decoding, EXIF rotation, and details sidebar |
| [pulse](https://github.com/meridian-de/pulse) | Audio player with PipeWire output, waveform seeking, spectrum display, and queue |
| [reel](https://github.com/meridian-de/reel) | Video player with GPU decoding, streaming, subtitles, and MPRIS2 controls |
| [chord](https://github.com/meridian-de/chord) | Text editor with tabs, syntax highlighting, and live regular-expression search |
| [blink](https://github.com/meridian-de/blink) | Markdown editor with live preview, typeset math, folder sidebar, and HTML/PDF export |

## Installing on Fedora

Packages are built in the [`sachesi/meridian`](https://copr.fedorainfracloud.org/coprs/sachesi/meridian/) Copr repository:

```sh
sudo dnf copr enable sachesi/meridian
sudo dnf install meridian spiral caret locus frame pulse reel chord blink
```

## Building apps with Meridian

The toolkit crates are published on [crates.io (`meridian-toolkit`)](https://crates.io/crates/meridian-toolkit) and documented in the [toolkit book](https://github.com/meridian-de/meridian/tree/main/docs/toolkit-book) and [Human Interface Guidelines](https://github.com/meridian-de/meridian/tree/main/docs/hig).
