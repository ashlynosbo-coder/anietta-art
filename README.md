# anietta.art — Anietta Weckauff

This is the code for Anietta's portfolio website. It is deliberately simple:

- **One page, one file.** Everything on the page lives in `index.html`: text, layout, colors and the small bit of JavaScript.
- **Photos go in `images/`.**
- **There is no build step and nothing to install.** Whatever is in this folder is exactly what the website shows.

```
index.html     ← the whole website
images/        ← all photos
README.md      ← this guide (for humans)
AGENTS.md      ← instructions for AI coding assistants
CLAUDE.md      ← points Claude Code to AGENTS.md
CNAME          ← tells GitHub Pages the domain is anietta.art (don't delete)
.nojekyll      ← tells GitHub Pages to serve the files as they are (don't delete)
```

---

## Three ways to make changes

### 1. Ask an AI assistant (easiest)
Open this folder in an AI coding assistant such as Claude Code, Cursor or GitHub Copilot, and describe what you want in plain words. Some examples:

- "Replace the hero photo with images/new-hero.jpg"
- "Add a blog post called *Why I study AI and Society* with a link to …"
- "Change my email to …"
- "Add these three photos to the gallery with captions …"
- "Make the background a bit warmer"
- "Remove the Writer section"

The assistant reads `AGENTS.md` first, so it knows how this site is organized and what to leave untouched.

### 2. Edit in the browser on GitHub (no tools needed)
1. Open the repository on github.com.
2. Click `index.html`, then click the ✏️ pencil icon.
3. Search with Ctrl/Cmd + F for **`EDIT HERE`**. Every spot you're likely to change has one of these notes.
4. Make your change, then click **Commit changes**. The live site updates within a minute or two.

To **add a photo**, open the `images` folder on GitHub and choose **Add file → Upload files**. Then put its filename into `index.html` as described below.

### 3. On your own computer
Download the folder and double-click `index.html` to preview it in your browser. Edit the file in any text editor (VS Code is free), then upload the changes to GitHub.

---

## Common edits (cheat sheet)

| I want to… | Search `index.html` for… |
|---|---|
| Change the hero photo | `EDIT HERE: hero image` |
| Change the headline | `EDIT HERE: headline` |
| Add or remove gallery photos | `EDIT HERE: GALLERY PHOTOS` |
| Change the Founder text or facts | `EDIT HERE: short description` / `EDIT HERE: key facts` |
| Change the artist statement | `EDIT HERE: artist statement` |
| Publish a blog post | `EDIT HERE: BLOG POSTS` |
| Change my story / offerings | `EDIT HERE: about me` |
| Change my email | `anietta.weckauff` (2 links + 1 line of text) |
| Change colors, fonts or section backgrounds | `COLORS & FONTS` / `SECTION COLORS` (top of the file) |

### Photo tips
- Use **JPG**, ideally **1600–2000 px on the long side** and under ~500 KB. [squoosh.app](https://squoosh.app) shrinks photos for free.
- Name files in **lowercase-with-dashes**, e.g. `womeninstem-panel-2026.jpg`. Avoid spaces and umlauts.
- The hero photo looks best when it's **wide (landscape)**.
- Always fill in the `alt="…"` text: a short description of the photo, for screen readers and Google.

---

## Hosting & domain (reference)

- **Hosting:** GitHub Pages (free). Settings → Pages → *Deploy from a branch* → `main` / root.
- **Domain:** `anietta.art`, registered at Namecheap. In Namecheap → Domain List → Manage → **Advanced DNS**, these records point the domain at GitHub Pages:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | *your-github-username*.github.io. |

- **Renewal:** Domains must be renewed every year. Turn on auto-renew in Namecheap so the site never goes offline.
