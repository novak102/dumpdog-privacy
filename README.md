# DumpDog privacy site

Public page for the Marketplace privacy-policy URL. It contains **only** the rendered policy —
no plugin or agent source code. The product repositories stay private.

`index.html` is generated from `DeepMonitor/docs/release/privacy-policy.md`:

```bash
cd /Users/lpp/Documents/dump-dog
pandoc -f gfm -t html5 --template=privacy-site/page.html \
  --metadata title="DumpDog AI — Privacy Policy" \
  DeepMonitor/docs/release/privacy-policy.md -o privacy-site/index.html
```

`page.html` holds the styling; edit it rather than the generated `index.html`.

## Publish

1. Create a **public** repository, e.g. `dumpdog-privacy`.
2. Push these two files to `main`.
3. Settings → Pages → Deploy from a branch → `main` / `/ (root)`.
4. The policy URL becomes `https://<user>.github.io/dumpdog-privacy/`; put it in the Marketplace
   listing and in `plugin.xml` if JetBrains asks for it there.

Update the page whenever the policy changes; the effective date is inside the document.
