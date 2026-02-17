# Desktop Ninja — `manifest.yaml` Schema

A `manifest.yaml` lives at the root of every Desktop Ninja setup repo. It describes the setup so the platform can index, display, and install it.

## Top-level fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Human-readable name for the setup |
| `author` | string | yes | GitHub username of the author |
| `os` | string[] | yes | Supported operating systems (`macos`, `linux`, `windows`) |
| `description` | string | yes | One-line description |
| `tags` | string[] | no | Freeform tags for search/filtering |
| `modules` | module[] | yes | List of config modules (see below) |
| `install` | object | no | Installation instructions (see below) |

## Module fields

Each entry in `modules` describes one config unit (a dotfile, directory, or script).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique identifier (lowercase, kebab-case) |
| `name` | string | yes | Human-readable name |
| `description` | string | yes | What this module does |
| `path` | string | yes | Path inside the chezmoi source dir |
| `tags` | string[] | no | Module-level tags |
| `dependencies` | string[] | no | IDs of modules this one depends on |

## Install fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `prerequisites` | string[] | no | Shell commands to install dependencies |
| `quick` | string | no | One-liner to install the full setup |

## Notes

- Paths use chezmoi naming conventions (`dot_` prefix for dotfiles, `dot_config/` for `~/.config/`, etc.)
- The `quick` install command should use `chezmoi init --apply <org>/<repo>`
- Modules can be installed individually by targeting their `path` in chezmoi
