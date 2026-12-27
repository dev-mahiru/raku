# Raku

**A lightweight, keyboard-focused file manager for Linux.**

Raku is a minimal GTK4 file manager designed to keep file navigation fast, direct, and out of the way. It combines a compact interface with keyboard-driven navigation and practical file operations.

> Raku is an early-stage project. Features and interfaces may change as development continues.

## Features

- Minimal dark interface with a compact Places sidebar and file details.
- Keyboard-driven navigation with Vim-style selection.
- Favorites and removable Places entries.
- File and folder operations: copy, cut, paste, rename, and move to Trash.
- Drag and drop support.
- Hidden-file visibility toggle.
- Directory loading and metadata work performed asynchronously.
- Removable-device discovery and mount/eject actions.
- Configurable UI font size.
- Command prompt with command completion and path expansion.
- Trash management with restore and automatic cleanup.

## Requirements

- Linux
- GTK 4.8 or newer
- Rust toolchain (stable)
- pkg-config and a C toolchain

### Install build dependencies

**Void Linux**
```sh
sudo xbps-install -S gtk4-devel pkg-config gcc
```

**Arch Linux**
```sh
sudo pacman -S gtk4 pkgconf base-devel
```

**Debian / Ubuntu**
```sh
sudo apt install build-essential pkg-config libgtk-4-dev
```

Install Rust using [rustup](https://rustup.rs/) if it is not already available.

## Build from source

```sh
git clone https://github.com/dev-mahiru/raku.git
cd raku
cargo build --release
```

The executable will be available at:

```text
target/release/raku
```

Run it with:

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
| `Shift+Delete` | Delete selected items permanently (confirmation required) |
| `Ctrl+c` / `Ctrl+x` / `Ctrl+v` | Copy / cut / paste |
| `Ctrl+Shift+n` | Create a new folder |
| `Ctrl+Shift+h` | Toggle hidden files |
| `Space`, then `b` | Toggle sidebar |
| Mouse buttons 8 / 9 | Back / forward |

## Contributing

Contributions are welcome. Whether it is a bug fix, feature, documentation improvement, or usability suggestion, feel free to get involved.

1. Fork the repository.
2. Create a branch for your change.
3. Make your changes and test them locally.
4. Open a pull request with a clear description of what changed and why.

For substantial changes, opening an issue first is encouraged so the approach can be discussed before implementation.

Please keep contributions focused, respect the project's minimal design goals, and avoid introducing unnecessary dependencies.

## Bug reports and feature requests

Use [GitHub Issues](https://github.com/dev-mahiru/raku/issues). Include reproduction steps, expected behavior, actual behavior, and relevant system details when reporting a bug.

## License

Raku is licensed under the [MIT License](LICENSE). You are free to use, modify, and distribute the project under its terms.
