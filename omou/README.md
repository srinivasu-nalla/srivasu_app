# Omou

One page for my best quotes, images and YouTube videos.
Live at `/omou`. No build step, no framework.

## Files

- `index.html` – layout and JS (you rarely touch this), plus a small block of Omou-only CSS
- `data.json` – all content (you edit this)
- `README.md` – this file

Omou reuses the homepage's shared files, so the look stays in sync with the rest of the site:
`/styles/styles.css` (colors, navbar, cards, footer, dark mode), `/js/script.js` (dark-mode toggle, footer year), `/js/utils.js` (`debounce`) and `/images/*.webp` (navbar icons). Don't move or rename these.

## Add a new item in 30 seconds

1. Open `omou/data.json` on GitHub and click the pencil (edit) icon.
2. Paste a new block at the **top** of the list (newest first). Keep the comma after `}`:

```json
{
  "type": "Motivation",
  "title": "Short title",
  "text": "The quote or note.",
  "image": "",
  "youtube": "",
  "source": ""
},
```

3. Fill in the fields, then **Commit changes**. The site updates in about a minute.

## Fields

| Field     | Required | Notes |
|-----------|----------|-------|
| `type`    | yes | Exactly one of: `Motivation`, `Life`, `Work / Career`, `Health`, `Money` |
| `title`   | yes | Short heading |
| `text`    | yes | Quote or note. A plain string, or a list of bullet points (see below) |
| `image`   | no  | Full image URL, or `""` |
| `youtube` | no  | Any YouTube link (`watch?v=`, `youtu.be/`, `shorts/`), or `""`. If there is no image, the video thumbnail is used |
| `source`  | no  | Author, book, channel, or `""` |

## Bullet points in `text`

Two ways, pick whichever is easier:

```json
"text": ["TV", "Alcohol", "Work"]
```
Every item in the list becomes a bullet.

```json
"text": "Too much is not good:\n- TV\n- Alcohol\n- Work"
```
In a string, use `\n` for a new line. Lines starting with `- ` become bullets and other lines stay normal text.

A collapsed card shows the first 3 bullets; tap the card to see all of them.

## Tips

- **Videos** load only when you tap the play button (thumbnail first), so the page stays fast.
- **Images**: for your own, put the file in `omou/img/` and use `"image": "img/photo.webp"`. Prefer `.webp` under 200 KB.
- **New category**: use any new `type` in `data.json` and its chip appears automatically. To control its position, add it to the `TYPES` list near the top of the script in `index.html`.
- **Colors / fonts**: change the `:root` variables in `/styles/styles.css`. Omou and the homepage update together.
- **JSON rules**: double quotes only, a comma between items, no comma after the last item. If the page shows "Could not load data.json", paste the file into https://jsonlint.com to find the typo.
- **Test locally**: run `python3 -m http.server` at the **repo root** (not inside `omou/`, or `/styles/styles.css` won't be found), then open `http://localhost:8000/omou/`. Opening the file directly will not work because browsers block `fetch` on `file://`.

## Deploy

Copy the whole `omou/` folder into the root of your GitHub Pages repo (next to `index.html`, `styles/`, `js/`), commit, push.