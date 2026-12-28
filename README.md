# HTZ World Elite Cashback page (3 audiences)

A static HTML version of the htzone.co.il/cashback page, with one link for three audiences:

| Hash | Audience |
|---|---|
| `#active` (default) | Active, has the old HTZ card |
| `#dormant` | Dormant card holders |
| `#new` | No card |

## Files
- `index.html`: the page (markup, CSS and vanilla JS).
- `content.json`: all copy per audience, the sections hidden per audience, and settings such as `defaultAudience` and `teamAlways`.
- `site.css`: the site's original CSS bundle.
- `img/`, `fonts/`: images, logos, videos and the Polin / Google Sans fonts.

## Open locally
Double-click `index.html`. Browsers block reading `content.json` from a local file, so this export also carries a copy of `content.json` inside `index.html` (`<script id="htz-content">`), and the page falls back to it.

When served over http (or in the artifact), the page reads `content.json` itself. If you edit `content.json` and open the file directly, either re-export, or serve the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/#active

## Before going live
Set `"teamAlways": false` in `content.json` so the internal audience switcher is hidden from customers.

## Client link
The page on GitHub Pages is for the client: the round button switches desktop / mobile directly, without the menu. This is not in the artifact. It lives in `client-toggle.html`, and is pasted into `index.html` right before `</body>`. After syncing `index.html` from the artifact, paste it in again.
