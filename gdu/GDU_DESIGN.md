# gdu (Glow Dependency Utility)

Use [the package manager built by GlowLang-core](https://github.com/anshumali19/GlowLang-core/tree/main/tools/gdu)
for the commands below. The older C source in this directory lacks the
signed registry check. The core build produces `bin/gdu` with `make tools`.

## Commands

| Command | What it does |
|---------|--------------|
| `gdu init` | Create `Glow.deps` and the `.glow_pkg/` folder in the current project |
| `gdu install <pkg>[@version]` | Download a package and add it to `Glow.deps` |
| `gdu install` | Install everything listed in `Glow.deps` (pinned by `Glow.lock` when present) |
| `gdu add <pkg> [version]`, `gdu add --url <url>` | Add a dependency |
| `gdu remove <pkg>` | Remove a dependency and its file |
| `gdu resolve` | Resolve versions and write `Glow.lock` (with SHA-256 checksums) |
| `gdu verify [pkg]` | Check installed packages against their SHA-256 checksums |
| `gdu list`, `gdu info <pkg>`, `gdu outdated` | Inspect packages |
| `gdu search <text>` | Search the registry's `index.txt` by name and description |
| `gdu publish <pkg> <version>` | Write `publish/packages/<pkg>/` for a pull request to the registry; uploads nothing |
| `gdu cache list`, `gdu cache clean` | Manage the download cache |
| `gdu install glowlang` | Download the latest GlowLang release and add it to PATH |
| `gdu run <file>` | Run a GlowLang script |

## Files

* **`Glow.deps`** — one dependency per line: `name@version`, optionally followed by `(url)`.
  Lines starting with `#` are comments.
* **`Glow.lock`** — `name@version sha256:<hash>` per line, written by `gdu resolve`.
* **`.glow_pkg/<name>.glow`** — the installed package, inside the project.
* **`.glow_pkg/.cache/`** — downloaded versions, reused by later installs.

## Where packages come from

For a package install, core checks the project cache first, then a URL
from `Glow.deps` if supplied, then the project's `lib/<name>.glow`.
If none supplies a file, it looks in the registry. A registry download
must match the entry for `packages/<name>/<name>.glow` in the signed
`SHA256SUMS`. That check applies to registry downloads only.

The registry holds one source file per package. A version label alone
cannot recover an older file. If `Glow.lock` contains a checksum for the
package, the file must match it regardless of the source.

## How programs load packages

`use "name"` in a GlowLang program finds, in order: `name.glow` next to the program or in the
current directory, an installed package in `.glow_pkg/name.glow`, and `name.glow` in the
`lib/` folder bundled with GlowLang.
