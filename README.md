# spike-look-and-feel
Throwaway spike repo - delete when the spike is done

Open `index.html` directly, or serve this directory with any static HTTP server.
There are no dependencies, build steps, or test tools.

The five stylesheets separate shared tokens, element defaults, named components,
app-owned colours/layout, and printing. `dialog.js` only opens native dialogs:
`showModal()` is Baseline Widely available, whereas HTML-only `commandfor` is
not. Closing, Escape, focus containment, and focus restoration are browser-native.
Everything else is static HTML and CSS; no external resources are requested.

Modern Web Guidance was used for native dialogs, labelled controls, semantic
tables, visible keyboard focus, and accessibility. No motion is introduced, and
the base stylesheet also respects `prefers-reduced-motion`.

## Print check

Print `index.html` for one page, or `print-test.html` for three static copies on
three pages. Use **A4 portrait, 100% scale, background graphics on, browser headers
and footers off**. The print test deliberately duplicates the printable content;
update its three copies if the sample changes.

`styles/print.css` uses:

- `@page { size: A4 portrait; margin: 12mm; }`.
- `break-before: page` between copies, with no forced trailing break.
- `break-inside: avoid` for cards, notices, empty states, and table rows.
- A compact 10 pt layout, three card columns, and two lower-panel columns.
- Hidden buttons, navigation, dialogs, skip links, and print-test instructions.
- `print-color-adjust: exact` and `-webkit-print-color-adjust: exact` to retain
  backgrounds (the browser/printer’s colour settings still take precedence).

Screen colours remain light-only, with six app-owned pastel card colours and one
shared accent. Table states and notices have text as well as colour cues.
