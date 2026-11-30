# In the Beginning Is Life — referenced edition (v0.4)

Hugo site for the referenced edition of *In the Beginning Is Life*, served at https://frdelib.org/ibl-v0.4/.
The unreferenced edition remains at https://frdelib.org/in-the-beginning-is-life/.

- Chapters live in `content/book/`; footnotes use the `cite` / `notes` shortcodes (`layouts/shortcodes/`), formatted in Chicago notes style from `data/references.yaml`.
- `data/sourcelinks.yaml` and `data/hlpages.yaml` link each note to its source: CC-licensed articles are hosted in `static/sources/` with the cited passages highlighted (opened at the cited page); others link to the free full text or the DOI.
- The full-book PDF is built in CI (`.github/workflows/hugo.yml`) by printing `/print/` with headless Chrome to `files/in-the-beginning-is-life-v0.4.pdf`.
