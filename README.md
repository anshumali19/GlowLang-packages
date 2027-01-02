# GlowLang Packages

The public package registry for [GlowLang](https://github.com/anshumali19/GlowLang-core). `gdu`, its package manager, comes with GlowLang.

## What comes with GlowLang 1.17.8?

The runtime includes `excel.write` and `gzip`. The bundled library includes `mail`,
loaded with `use "mail"`. Keep `lib/` with the matching runtime. None of these three
needs a registry install. See the [report examples](https://github.com/anshumali19/GlowLang-examples/tree/main/reports)
and [release notes](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.17.8.md).

## Packages

| Package | What it provides |
|---------|------------------|
| [`ai`](packages/ai) | Neural networks: `Layer`, `NeuralNet`, losses, optimizers, a training loop |
| [`database`](packages/database) | `Database` class over the built-in SQLite module |
| [`dataset`](packages/dataset) | Load, split, shuffle, batch and transform datasets |
| [`db`](packages/db) | Minimal SQLite `Model` helper |
| [`http`](packages/http) | HTTP client: `HttpClient`, `http_get`, `http_post`, `http_post_json` |
| [`json`](packages/json) | JSON path queries, schema validation, diff, merge, pretty-printing |
| [`middleware`](packages/middleware) | Middleware pipeline for HTTP requests and responses |
| [`ml_pipeline`](packages/ml_pipeline) | Machine-learning pipeline steps |
| [`natural`](packages/natural) | Natural-language helpers: `keep`, `apply`, `even`, `avg`, `root`, `dist` |
| [`tensor`](packages/tensor) | Tensor creation, statistics, activations and matrix helpers |
| [`web`](packages/web) | Web framework: router, middleware, JSON responses |

## Using a package

```bash
gdu install json
```

`gdu` saves the package as `.glow_pkg/json.glow` in your project and records it in `Glow.deps`. For a
registry download, it checks the signature on `SHA256SUMS` and matches the package
against its checksum. See [where packages come from](https://github.com/anshumali19/GlowLang-core/blob/main/tools/gdu/GDU_DESIGN.md) for
cache, URL and local file handling.
Save this as `app.glow` and run `glowlang run app.glow` in the same directory.
The last line prints `Ada`.

```glow
use "json"

let data = json.parse('{"user": {"name": "Ada"}}')
show jpath(data).get("user.name")
```

`use "name"` looks for `name.glow` next to the importing file or in the current directory first, then for an installed package in
`.glow_pkg/`, then in GlowLang's bundled `lib/` folder.

## Updating a package

The registry holds one copy of each package. To get the newest one, delete the `.glow_pkg/.cache` folder
in your project, where `gdu` keeps earlier downloads, and run `gdu install <name>` again.

Do this for `web`, `db` and `middleware` if you installed them before 25 December 2026. The older `web`
could send files from outside the folder given to `set_static`, the older `db` put values into the SQL
text, and in both `web` and `middleware` a line break in a header value could add headers to a response.

If `gdu` says that a package does not match `Glow.lock`, delete its line there, install it, and run
`gdu resolve`.

GlowLang comes with its own `web`, `db`, `middleware`, `ai`, `dataset`, `ml_pipeline` and `natural`, so
`use` finds those without installing anything.

## Installing GlowLang and `gdu`

Use the [installation guide](https://github.com/anshumali19/GlowLang-core/blob/main/README.md)
or download an archive from [Releases](https://github.com/anshumali19/GlowLang-packages/releases).
Keep the bundled `lib/` with the executables. In a configured Linux source
checkout of GlowLang-core, `make` builds both executables and `make tools`
builds just `bin/gdu`.

## Contributing a package

See the [package contributor guide](CONTRIBUTING.md).

## License

The packages are released under the Apache License 2.0, as GlowLang itself is: see [LICENSE](LICENSE).
Programs you write with these packages are yours.
