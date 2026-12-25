# Contributing a Package

Start in the repository root with the current GlowLang-core tools on PATH.

1. **Fork** this repository and create a branch.
2. Create a directory `packages/<name>/` (lowercase, words joined with `_`).
3. Add the package source as **`packages/<name>/<name>.glow`**. This is the file `gdu install
   <name>` downloads; users load it with `use "<name>"`.
4. Add `packages/<name>/package.json` (format below).
5. Add `packages/<name>/README.md` with a short description and a usage example that runs.
6. Test the source from a clean directory before publishing. For example,
   for the existing JSON package, run these commands in a fresh checkout.

   ```bash
   mkdir -p demo/.glow_pkg
   cp packages/json/json.glow demo/.glow_pkg/
   printf '%s\n' 'use "json"' 'show jpath({"user": {"name": "Ada"}}).get("user.name")' > demo/app.glow
   (cd demo && glowlang run app.glow)
   ```

   Expect `Ada`. For your own package, change the file and the example
   together. Check a function result as well as the import.

   The tests of the existing packages are in `tests/`; run them from the repository root, for example
   `glowlang run tests/test_web.glow`.

7. Run `glowlang run scripts/make_index.glow` from the repository root. It rewrites `index.txt`,
   the list `gdu search` reads, from every `package.json`. Commit `index.txt` with the package.
   Do not edit `SHA256SUMS` or `SHA256SUMS.sig`: after a merge, the sign workflow writes the
   checksum of every package file and signs it, and `gdu` installs only files that match.
8. Commit with a sign-off (`git commit -s`, Developer Certificate of Origin) and open a pull
   request.

## `package.json`

```json
{
  "name": "your_package",
  "version": "1.0.0",
  "author": "Your Name",
  "repo": "https://github.com/anshumali19/GlowLang-packages",
  "entry": "your_package.glow",
  "description": "One sentence on what it does.",
  "license": "Apache-2.0"
}
```

`entry` is the file name inside the package directory. Versions use `MAJOR.MINOR.PATCH`.

## Guidelines

* Package functions and blueprints share the program's global namespace: prefix helper names
  (for example `json_merge`, not `merge`) so they do not replace other definitions.
* Use only functions that exist in GlowLang today; see the
  [language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md).
* Everyone who installs a package gets the same file, whatever their GlowLang version. Words added in
  1.17.1, such as `give back` and `loop when`, are a syntax error in older versions, so write `return` and
  `while` in packages for now.
* Describe what the package really does — no performance claims without a benchmark.

A maintainer will review the pull request. After the merge and a successful signing run, `gdu install <name>` can fetch the
package.

By contributing you agree that your package is licensed under the Apache License 2.0
(see [LICENSE](LICENSE)), and you keep the copyright in your work.
