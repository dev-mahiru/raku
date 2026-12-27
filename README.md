# Raku

**A lightweight, keyboard-first file manager for Linux.**

Raku is a minimal file manager built with Rust and GTK4. It focuses on direct navigation, a clean interface, and efficient keyboard-driven file management.

> **Project status:** Early development. Features and interfaces may change. Back up important data before using Raku for operations on files you cannot afford to lose.

## Features

- Minimal dark interface with a Places sidebar, file view, and details panel.
- Vim-style keyboard navigation and a command prompt.
- Favorites and removable Places entries.
- Copy, cut, paste, rename, and drag-and-drop operations.
- Move files to Trash, restore them, and manage trashed items.
- Hidden-file visibility toggle.
- Asynchronous directory loading and metadata work.
- Removable-device discovery, mount, and eject actions.
- Adjustable interface font size.
- Command completion and shell-style path expansion.

## Requirements

- Linux
- GTK 4.8 or newer
- Rust stable toolchain (for building)
- `pkg-config` and a C toolchain

### Build dependencies

**Void Linux**

Run as root (or use `su -c`):

```sh
xbps-install -S gtk4-devel pkg-config gcc
```

**Arch Linux**

```sh
sudo pacman -S gtk4 pkgconf base-devel
```

**Debian / Ubuntu**

```sh
sudo apt install build-essential pkg-config libgtk-4-dev
```

Install Rust with [rustup](https://rustup.rs/) if it is not already available.

## Build from source

```sh
git clone https://github.com/dev-mahiru/raku.git
cd raku
cargo build --release
```

Run the application:

```sh
./target/release/raku
```

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `j` / `k` | Move selection down / up |
| `Enter` | Open selected item |
| `Backspace` | Go to parent directory |
| `Ctrl+h` | Navigate backward |
| `Ctrl+l` | Navigate forward |
| `:` | Open command prompt |
| `F2` | Rename selected item |
| `F5` | Refresh current directory |
| `Delete` | Move selected items to Trash |
| `Shift+Delete` | Permanently delete selected items (confirmation required) |
| `Ctrl+c` / `Ctrl+x` / `Ctrl+v` | Copy / cut / paste |
| `Ctrl+Shift+n` | Create a new folder |
| `Ctrl+Shift+h` | Toggle hidden files |
| `Space`, then `b` | Toggle sidebar |
| Mouse buttons 8 / 9 | Navigate backward / forward |

## Continuous integration

GitHub Actions checks formatting, builds the release binary on Ubuntu 24.04, and uploads an `x86_64` Linux binary as the `raku-linux-x86_64` artifact.

To download the latest build:

1. Open [Actions](https://github.com/dev-mahiru/raku/actions).
2. Select the latest successful **CI** run.
3. Download the `raku-linux-x86_64` artifact under **Artifacts**.

Artifacts are retained for 30 days. The binary is dynamically linked and requires GTK4 and its runtime dependencies on the target system.

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

- Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
- Use [GitHub Issues](https://github.com/dev-mahiru/raku/issues) for bugs and feature requests.
- Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Please report security vulnerabilities privately. See [SECURITY.md](SECURITY.md).

## License

Raku is distributed under the [MIT License](LICENSE).
