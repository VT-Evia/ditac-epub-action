# ditac-epub-action

Convert a DITA map to **EPUB** or **EPUB 3** using the XMLmind **DITA Converter (ditac)** — directly in GitHub Actions.  
No local install required: the action downloads and caches `ditac`, builds your `.epub`, and can optionally validate with **EPUBCheck**.

> ✅ Java 8+ (runner uses Temurin 17 by default)  
> ✅ Optional EPUBCheck validation  
> ✅ Caching by `ditac` version

---

## Quick start

```yaml
- uses: VT-Evia/ditac-epub-action@v1
  with:
    map: docs/document.ditamap
    output: out/book.epub
    format: epub3              # or 'epub'
    resources-dir: docs/res    # (CSS/images packaged into the EPUB)
    validate-with-epubcheck: 'true'
```

---

## Example workflow (build & upload EPUB)

```yaml
name: Build DITA EPUB with ditac
on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-epub:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build EPUB 3
        uses: VT-Evia/ditac-epub-action@v1
        with:
          map: docs/document.ditamap
          output: out/book.epub
          format: epub3
          resources-dir: docs/res
          validate-with-epubcheck: 'true'

      - name: Upload EPUB artifact
        uses: actions/upload-artifact@v4
        with:
          name: book-epub
          path: out/book.epub
```

---

## Inputs

| Input | Required | Default | Description |
|---|:--:|---|---|
| `map` | ✅ | — | Path to your DITA map (e.g., `docs/document.ditamap`). |
| `output` | ✅ | — | Output path ending in `.epub` (e.g., `out/book.epub`). |
| `format` |  | `epub3` | `epub` or `epub3`. (Format is also inferred from `.epub` extension.) |
| `resources-dir` |  | `res` | Folder passed to `-p xsl-resources-directory` (CSS/images included in EPUB). Created if missing. |
| `ditac-version` |  | `3_18_2` | `ditac` zip tag to download from XMLmind. |
| `java-version` |  | `17` | JDK installed via `actions/setup-java`. |
| `extra-args` |  | `''` | Advanced: extra flags passed to `ditac` (e.g., profiling properties). |
| `validate-with-epubcheck` |  | `true` | If `true`, runs EPUBCheck after build. |
| `epubcheck-version` |  | `5.1.0` | EPUBCheck release to download when validation is enabled. |

---

## Tips

- **Styling:** Put your CSS/images in the folder you pass as `resources-dir`. They’ll be packaged into the EPUB.
- **Project roots:** The action runs `ditac -r .`, so relative paths in your map are resolved from the repo root unless you adjust `map`.
- **Extra flags:** Use `extra-args` for profiling properties or other `ditac` options you want to pass through.

---

## Common issues

- **404 downloading ditac:** Ensure `ditac-version` matches a published XMLmind zip tag (e.g., `3_18_2`). XMLmind typically only hosts the latest release, so older tags may 404 over time.
- **No styling in EPUB:** Confirm `resources-dir` is set and contains your CSS (e.g., `docs/res/styles.css`).
- **Validation fails:** Open the Action logs to see EPUBCheck messages; fix issues in your content or metadata and re-run.

---

## Local/self testing

This repo includes a self-test workflow (`.github/workflows/test.yml`) that:
- uses the action locally (`uses: ./`),
- builds a sample `.epub` from `example/`,
- uploads it as an artifact.

You can also simulate on your machine with [`act`](https://github.com/nektos/act):
```bash
act -j build-epub
```

---

## Versioning & releases

- Tag releases as `v1.0.0`, then move a major tag (`v1`) to the latest compatible minor/patch.
- Consumers should reference `@v1` for stability.

---

## License

This action is released under **MIT** (see `LICENSE`).  
XMLmind **DITA Converter (ditac)** is distributed by XMLmind under its own license; this action downloads the official binary at build time.

---

## Credits

- **XMLmind DITA Converter (ditac)** — created and maintained by **XMLmind**. See the official site for documentation, downloads, and licensing: https://www.xmlmind.com/ditac/  
- **XMLmind** — for providing a robust DITA-to-EPUB toolchain that runs cleanly in CI environments.  
- **EPUBCheck** — the W3C community project used here for optional EPUB validation.  
- Trademarks and product names are the property of their respective owners.
- Your uncle ChatGPT.