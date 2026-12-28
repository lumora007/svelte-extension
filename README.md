# svelte-extension: "Scrape It!"

A small browser extension written in Svelte. It injects a **Scrape It!** button into a matching page and downloads the page's article titles and links as a CSV file.

Based on SpinSpire's example of building content-script extensions and userscripts with Svelte. See the [screencast](https://youtu.be/t6Azbr79ue0) and the [write-up](https://docs.google.com/document/d/1m3LpfjleJQLc8sNpLMSh1aAZjeHuwL7u2ToRj1YzFcM/edit).

## How it works

- [`public/manifest.json`](public/manifest.json) is a Manifest V2 extension. It injects `build/bundle.js` and `build/bundle.css` into `https://spinspire.com/articles`.
- [`src/App.svelte`](src/App.svelte) shows a fixed button in the top-right corner. A Svelte action (`use:scrape`) collects every `.title-link a` on hover, builds an escaped `title,url` CSV, and points the button's link at a Blob URL, so clicking it saves `data.csv`.
- [`src/metadata.js`](src/metadata.js) holds the userscript header, so the same bundle can also run under Tampermonkey or Violentmonkey.

## Build and load

```bash
npm install
npm run build    # outputs public/build/bundle.js and bundle.css
npm run dev      # rebuilds on change
```

In Chrome, open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the `public/` folder. Then visit the matching page.

To scrape a different site, change `matches` in the manifest and the selector in `App.svelte`.

> Chrome is phasing out Manifest V2. Moving to MV3 means setting `"manifest_version": 3`; the `content_scripts` block stays the same.
