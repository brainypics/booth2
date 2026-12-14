# Brainy Pics – guest photo page for booth 2 (Cloud mode)

Guest page of the **second booth PC (ms01)**: `https://brainypics.github.io/booth2/`
(booth 1 uses `https://brainypics.github.io/`). Same page as booth 1, made by PhotoboothPro
`tools/make_cloud_page.py` (0.17.3); only `config.json` differs: it points to booth 2's own Google Apps Script
("Brainy Pics list" in booth 2's own Google account, with its own KEY).

Nothing secret is in this repo. The photos stay in booth 2's Google Drive; the script lists them only for a link
with the right secret code (the key is kept in the script's settings, never here).

| File | What it is |
|---|---|
| `index.html` | The guest page (copy of PhotoboothPro `assets/guestweb/index.html` with the Cloud marker): change it there, not here. |
| `config.json` | `{"script": "<Web app URL of booth 2's Google Apps Script>"}` |
| `apps-script/Code.gs` | The Google Apps Script pasted into script.google.com. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

Set-up steps: same as the README of `brainypics/brainypics.github.io` (A Google Drive, B script, C Pages, D booth
program), with booth 2's Google account, its own KEY (Settings › Guest QR › Copy key on ms01) and
Cloud page address `https://brainypics.github.io/booth2/` in the booth program.
When the guest page changes in PhotoboothPro, update BOTH repos (booth 1 and booth 2).
