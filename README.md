# CSV Lens

A tiny, original browser tool for inspecting the quality of comma-separated data. It runs locally without setup, dependencies, network requests, storage, or a backend.

## Use

1. Open `index.html` in a modern browser.
2. Select a UTF-8 CSV file or paste its contents. **Try sample** loads fictional data.
3. Toggle whether the first record is a header, then select **Analyze**.

The inspector reports data-row and column counts, missing cells, exact duplicate records, uneven row widths, duplicate and blank headers, and distinct non-empty values per column. Quoted commas, escaped quotes, multiline fields, BOM, CRLF and LF are supported.

## Limits

The first record defines expected width. Short rows count missing cells; extra cells are flagged via uneven-row counts but omitted from the column profile. Blank and whitespace-only expected cells count as missing. Header duplicates are case-insensitive after trimming; duplicate records and distinct values are exact and case-sensitive. Blank lines are records. Malformed quoting is rejected, and other delimiter or legacy text encodings aren't supported. Inputs are limited to 5 MiB and 500,000 parsed fields / expanded cells. Preview and column display are capped at 50 records and 50 columns. This is an inspector, not a CSV repair tool.

## Development

No build step. Run `node --test tests.cjs` with Node.js 18+ to exercise the parser and analyzer from the HTML script itself.

Contributions and clear reproducible bug reports are welcome.

## License

MIT. See [LICENSE](LICENSE).
