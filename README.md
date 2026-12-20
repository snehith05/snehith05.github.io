# snehith05.github.io

My portfolio, live at **https://snehith05.github.io**.

The whole site is one plain HTML file (`index.html`) with no build step. Every change pushed to this repository goes live on GitHub Pages in about a minute.

## Make a change

### From VS Code (recommended)

1. Open this folder in VS Code.
2. Edit `index.html`, or replace a file in `assets/`.
3. Preview: double-click `index.html` to open it in your browser, and refresh after each save.
4. Publish: in the Source Control panel, type a short message, click **Commit**, then **Sync Changes**. Or in a terminal:

   ```sh
   git add -A
   git commit -m "Add DevHost result"
   git push
   ```

5. Wait about a minute, then reload https://snehith05.github.io.

### From the browser

Open this repository on GitHub, click `index.html`, click the pencil icon, make the edit, then click **Commit changes**. It goes live the same way.

If you edit on GitHub, run `git pull` in VS Code before your next local edit so both copies stay in step.

## Where things are

`index.html` is split into labelled sections. Press Ctrl+F and search for the label.

| To change | Search for |
|---|---|
| Photo, name, bio, status, links, highlights | `PROFILE` |
| The intro, the code block, "Building now" | `README:` |
| Pinned project cards | `Pinned` (six `<li class="pin">`) |
| One project's text | `PROJECT: aegis`, `PROJECT: akasha`, `PROJECT: repelnt` … |
| A project's repo name, badge, language, code button | the `<header class="repo-head">` at the top of its `<article>` |
| Add a big project | copy a whole `<article class="case">` … `</article>` block, including its `repo-head` |
| Add a small project | copy one `<article class="build">` block in `MORE BUILDS` |
| Add a hackathon or result | copy one `<li>` in `HACKATHONS` (newest first) |
| Skills | `SKILLS` |
| Degree, about me | `EDUCATION AND ABOUT` |
| Email, LinkedIn | `CONTACT` |
| Colours (dark) and fonts | the `:root {` block at the top of the `<style>` |
| Colours (light) | `:root[data-theme="light"]` and the `prefers-color-scheme: light` block above it |

The search (press `/` on the page) builds its list from the page itself, so a new project, build, hackathon or skill shows up in it without any extra step.

Anything still marked **TO ADD** on the page is a `class="todo"` box. Replace the whole `<span class="todo">…</span>` with the real text or link.

## Files

| File | What it is |
|---|---|
| `resume.pdf` | The résumé the buttons open. To update it, replace the file and keep the name. |
| `assets/portrait.webp` | The cut-out photo in the round profile picture: transparent background, 900 × 1345. |
| `assets/og.jpg` | The picture shown when the link is shared on LinkedIn or WhatsApp: 1200 × 630. |
| `assets/*.webp` | Project screenshots. Keep each image under about 200 KB. |
| `favicon.svg` | The browser-tab icon. |
| `robots.txt`, `sitemap.xml` | Help search engines find the site. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |
