# MADA spinning dreidel

A 3D dreidel that spins and wanders across any website, trailing a gold ribbon and sparkles. Its path and pace keep changing, the spin runs down, and at random moments (every 20 seconds to a minute or so) it falls over, lies a moment, and gets back up.

**See it:** https://madacenter.github.io/mada-dreidel/

## Put it on your website

Add this one line to your page, just before `</body>`:

```html
<script src="https://madacenter.github.io/mada-dreidel/dreidel.js" async></script>
```

That is all. The file is served straight from this GitHub repository (GitHub Pages), so there is nothing to install or host. When we improve the dreidel here, your site gets the new one by itself.

- The dreidel floats over the page. Clicks, links and scrolling pass through it.
- It needs nothing else from your site and does not change anything on it.
- To remove it, delete the line.

### Where the line goes

| Site builder | Where to paste it |
| --- | --- |
| Plain HTML | Just before `</body>` |
| Webflow | Site settings → Custom code → Footer code (or a page's own settings → Before `</body>` tag) |
| WordPress | A "header and footer scripts" plugin → Footer; or your theme's footer |
| Squarespace | Settings → Advanced → Code injection → Footer |
| Wix | Settings → Custom code → Add code → Body, end |
| Shopify | `theme.liquid`, just before `</body>` |

### Options

Add these to the same line if you want them:

```html
<script src="https://madacenter.github.io/mada-dreidel/dreidel.js" data-size="200" data-trail="off" async></script>
```

| Option | What it does |
| --- | --- |
| `data-size="200"` | Height of the dreidel in pixels. Without it, the size follows the window (130 to 300 px). |
| `data-trail="off"` | No ribbon or sparkles, just the dreidel. |

## Host the file yourself

If you would rather keep your own copy (it then stays exactly as you downloaded it):

1. Download [`dreidel.js`](dreidel.js) from this repository (open the file, then the download button).
2. Upload it to your own website, next to your pages.
3. Point the line at your copy:

```html
<script src="/dreidel.js" async></script>
```

### Or with your own GitHub copy

1. Press **Fork** at the top of this page to make your own copy of the repository.
2. In your copy: **Settings → Pages → Source: Deploy from a branch → `main` → Save**.
3. After a minute your copy is live at `https://YOUR-NAME.github.io/mada-dreidel/`, and the file at `https://YOUR-NAME.github.io/mada-dreidel/dreidel.js`. Use that address in the line.

## Good to know

- It needs WebGL (every current browser has it). Where there is none, nothing is shown and the page is unaffected.
- The file is about 600 KB and loads after the page (`async`), so it does not slow the page down.
- Everything is inside the one file: no cookies, no tracking, no other requests.

## Credits

Made at [MADA Community Center](https://www.madacentre.com), Montreal. The file includes [three.js](https://threejs.org) r128 (MIT licence) and the Hebrew letters of the [Frank Ruhl Libre](https://fonts.google.com/specimen/Frank+Ruhl+Libre) font (SIL Open Font License 1.1). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
