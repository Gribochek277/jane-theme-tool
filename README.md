> Sanitized mirror of Forgejo `serhii/jane-theme-tool`. Source code is not published here.
>
> Commit texts: `commits/`. Need the code? Email: sergeyalpatov1@gmail.com
> Source: Forgejo `serhii/jane-theme-tool` | Synced: 2026-12-29T10:44:33Z

---

# Loom

Loom is a desktop tool. It gets 16-color palettes from wallpapers and makes cohesive themes for editors, terminals, and other software.

## Features

- Get palettes with some color modes.
- Adjust colors, brightness, contrast, and tone curves.
- Preview desktop, terminal, and editor colors.
- Keep blueprints and put them back.
- Make software templates and post-apply scripts.

### More features

- Use the CLI and Unix socket for remote control.
- Import wallpapers from local data, Wallhaven, and GitHub.

## Standalone behavior

Theme data goes to `~/.config/loom/theme`. It does not activate a native desktop theme.

With Hyprland and hyprpaper, Loom sets the desktop wallpaper during theme apply.

Aether stays isolated. Loom uses `loom://`, Loom browser data, and Loom data directories. Loom accepts `aether://` input during coexistence. Loom does not change the Aether URL handler.

## Build

Install Go, the Wails CLI, Node.js, and the WebKitGTK development packages.

```sh
make build
```

Loom writes the binary to `build/bin/loom`.

## CLI examples

```sh
loom --generate ~/wallpaper.jpg
loom --apply-blueprint "My Theme"
loom --list-blueprints
loom --help
```

## Documentation

- [Installation](docs/installation.md)
- [CLI](docs/cli.md)
- [Data directories](docs/filesystem.md)
- [Blueprints](docs/blueprints.md)
- [Custom software](docs/custom-apps.md)
- [Custom templates](docs/custom-templates.md)

### More guides

- [Protocol handler](docs/protocol-handler.md)
- [Web handler](docs/web-handler.md)
- [Translations](docs/translations.md)
- [Help](docs/troubleshooting.md)

## Repository

The repository URL stays `http://100.110.77.11/serhii/jane-theme-tool.git`.
