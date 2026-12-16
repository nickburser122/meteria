# Materia — drug ledger

Based on https://github.com/nickburser122/meteria at `da81a4bfd1421096eea019576b2a189b3ef15757`. Open `index.html` directly or serve the project root over HTTPS. No build, account or external asset requests. This copy is not deployed and has no public URL.

## Working with ledgers

- Ledgers opens a list of local datasets. Create an empty one, optionally reusing the current column labels, optional IDs and print settings. Edit its title in the header. A restored JSON backup always opens as a separate ledger, without replacing existing records. Backups include the full current ledger regardless of filters.
- Each ledger retains the drug schema: optional ID No. and ID Vol., Name, Class, Budget class, Price, Stock and Expended. Columns changes labels and optional ID visibility. The fields retain their meaning in grouping, totals and summaries.
- Enter a name, select the number of prices with × or ↑/↓ and press Enter. Known names inherit classification. Editing a classification fills blank siblings. Name, class and budget fields offer suggestions. Arabic-Indic digits and Arabic numeric separators are supported.
- Same-name rows have group badges. The status bar jumps between identical rows or missing required fields. Click a heading to sort. Ctrl/Cmd+F focuses Filter; Enter opens the first match and Escape clears the filter. Totals, print and export follow the filter.
- Enter/Shift+Enter or ↑/↓ move along a column. Ctrl/Cmd+D duplicates a row with blank numbers. Use the footer arrows or Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z for session undo/redo. History is bounded and resets on switching ledgers or reloading.
- Import a workbook by dropping it or using Import. Review the suggested sheet, header row and English/Arabic column mappings, choose whether to carry names and skip duplicates, and preview before adding or replacing. Import also offers a workbook template. Supported files include XLSX, XLS, XLSM, ODS and CSV.
- Print & export includes pagination, running or page-end sums, preview and XLSX output with Ledger and Summary sheets. Summary includes totals and breakdowns by class, budget class and name.
- System, light and dark have separate buttons. System follows OS changes. The ring favicon is a fixed-color SVG, not a canvas image.

## Files and storage

`css/style.css`, `js/app.js`, `favicon.svg`, local Fraunces and Geist fonts and SheetJS 0.18.5 in `js/vendor/xlsx.full.min.js` are bundled. `sw.js` caches the application on supported secure origins for offline use.

Data stays in this browser profile and origin. The original `materia.v1` localStorage entry stays in place. Additional ledgers use `materia.v1.<id>` with title, rows, labels, optional column flags and print settings. `materia.active` stores the last selected key and `materia.theme` stores appearance. No cross-device sync or concurrent editing protection. Back up before changing browsers or origins. Storage limits depend on the browser.

## Remaining checks

Only static references and source were reviewed in this pass. Check keyboard history, backup round trips, mobile layout, offline reload, multi-sheet imports, Excel output and physical print pagination in a browser. European decimal formats and imported dates are not supported. Totals and exported numbers round to two decimals.
