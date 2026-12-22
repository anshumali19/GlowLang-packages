# GlowLang Packages

The public package registry for [GlowLang](https://github.com/anshumali19/GlowLang-core). Use the `gdu` shipped with GlowLang-core.
The older source in this repository does not check signed registry downloads.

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
against its checksum. See [where packages come from](gdu/GDU_DESIGN.md) for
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

## Installing GlowLang and `gdu`

Use the [installation guide](https://github.com/anshumali19/GlowLang-core/blob/main/README.md)
or download an archive from [Releases](https://github.com/anshumali19/GlowLang-packages/releases).
Keep the bundled `lib/` with the executables. In a configured Linux source
checkout of GlowLang-core, `make` builds both executables and `make tools`
builds just `bin/gdu`.

## Contributing a package

See the [package contributor guide](CONTRIBUTING.md). The local project linter
expects a different layout. Check the registry entry with the steps in the guide.

## License

The package manifests list Apache 2.0 with the Commons Clause.
The [core license](https://github.com/anshumali19/GlowLang-core/blob/main/LICENSE)
contains the Apache 2.0 text. Ask the maintainer to clarify the
package terms if you need to rely on them.
