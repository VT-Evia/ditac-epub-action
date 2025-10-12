# ditac-epub-action

Convert a DITA map to **EPUB/EPUB3** using the XMLmind **DITA Converter (ditac)** in GitHub Actions.

## Usage

```yaml
- uses: VT-Evia/ditac-epub-action@v1
  with:
    map: example/document.ditamap
    output: out/book.epub
    format: epub3            # or epub
    resources-dir: example/res
    validate-with-epubcheck: 'true'
