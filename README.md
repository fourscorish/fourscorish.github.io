# fourscorish.github.io

Public hosting (GitHub Pages) for the Annotated Edition Editor and its published pieces.
Everything in this repo is public. Sources (`.edition.json`) stay in Drive `works/`, never here.

`works/` holds Reuven's own pieces only; only he adds them. Anyone else who opens the editor works entirely
on their own device: works stay in their browser and in files they save to their own disk. The editor sends
nothing to this site or anywhere else.

| What | File | URL |
|---|---|---|
| Editor | `editor/index.html` | https://fourscorish.github.io/editor/ |
| User guides | `docs/*.html` | https://fourscorish.github.io/docs/ |
| Guides home in Hebrew | `docs/he/index.html` | https://fourscorish.github.io/docs/he/ |
| A piece | `works/<slug>.html` | https://fourscorish.github.io/works/<slug>.html |
| Root | `index.html` | sends visitors to gorenyekev.com |

## Add or update a piece
1. In the editor, **Export HTML**.
2. Rename the file to its slug: lowercase Latin letters, digits and hyphens, e.g. `yamim-levanim.html`.
3. On GitHub, open the `works` folder → **Add file** → **Upload files** → drop the file → **Commit changes**.
   Uploading a file with the same name replaces the old version; the URL stays the same.
4. The site updates within about a minute. A browser may show the old copy until a hard reload.
5. New piece: add a Wix 301 redirect from its Wix slug to its URL (see below).

Never rename a published file: that changes its URL.

## Wix 301 redirects
Wix dashboard → **SEO & GEO** → **Tools and settings** → **URL Redirect Manager** → **+ New Redirect** → **Single redirect**.
- Old URL: the path on gorenyekev.com, e.g. `/annotation-editor`
- New URL: the full GitHub URL, e.g. `https://fourscorish.github.io/editor/`

If a Wix page still exists at the old path, the page wins and the redirect does nothing. Delete that page first
(or move it to another slug and delete the redirect Wix creates for the move automatically).

## Editor updates
`editor/index.html` is a copy of `annotated-edition-editor.html` from the private repo
`fourscorish/annotated-edition-editor`. It is re-copied whenever that file changes on `main`.

## User guides
`docs/` is generated from `docs/*.md` in `fourscorish/annotated-edition-editor` by `node tools/build-docs.js <this checkout>`.
Don't edit the HTML here; edit the markdown there and rebuild. The editor's **Help** link opens `docs/`.
