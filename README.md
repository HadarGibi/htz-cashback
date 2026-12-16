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

## Run locally
The page loads `content.json` with `fetch`, so serve the folder instead of opening the file directly:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/#active

## Before going live
Set `"teamAlways": false` in `content.json` so the internal audience switcher is hidden from customers.
