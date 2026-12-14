# Instructions for AI coding assistants

This repository is the personal portfolio site of **Anietta Weckauff**, live at **https://anietta.art**. It is hosted on GitHub Pages from the `main` branch root. The owner is **not a developer**: she edits by asking you in plain language. Your job is to make her requested change cleanly and keep the site easy for her to understand later.

## Architecture (keep it this way)
- **One static page:** `index.html` holds all HTML, CSS (in one `<style>` block in `<head>`) and vanilla JS (one `<script>` at the end of `<body>`).
- **Photos:** `images/`, referenced with relative paths (`images/name.jpg`).
- **Fonts:** Google Fonts, *Cormorant Garamond* (serif headings) and *Inter* (sans body).
- **No build step, no frameworks, no package.json, no npm, no CDNs besides Google Fonts.** Do not introduce React, Tailwind, a static site generator, or bundlers unless she explicitly asks for that and you've explained the trade-off (she would lose the ability to edit the file directly).
- `CNAME` (contains `anietta.art`) and `.nojekyll` are required by GitHub Pages. Never delete or rename them.

## Page map (`index.html`, top to bottom)
| Block | Element / id | Notes |
|---|---|---|
| Header + menu | `header.site-header`, `#top` | Menu links must match section ids |
| Hero | `section.hero` | Full-bleed `<img>`, centered headline; crop via `object-position` |
| Intro | first section after hero | One centered headline + one label line |
| Gallery | `#work` → `.gallery` | Tight CSS-columns masonry, no visible captions; each item is `<figure class="reveal"><img …><figcaption>` (caption shows only in the lightbox) |
| 1. The Founder | `#founder.bg-founder` | `.split` photo + text; `.facts` list; honors in one `.small` line |
| 2. The Artist | `#artist.bg-artist` | Centered heading + a `.gallery` of her photography and artwork |
| 3. The Writer | `#writer.bg-writer` | Short intro + three small `<article class="post">` cards marked "Coming soon" |
| 4. The Individual | `#individual.bg-individual` | `.split` text + portrait; offerings in `.facts`; `mailto:` button |
| Footer | `footer` | `mailto:`, LinkedIn, Instagram |
| Lightbox | `.lightbox` + script | Includes every `.gallery figure` and every `img.photo` |

Each section is wrapped in `<!-- … SECTION START -->` / `<!-- … SECTION END -->` comments.

## Design intent
Image-led, minimal words, inspired by gabrielacobar.com. **Color blocking:** each section has its own background, defined once as a `--bg-*` variable in `:root` and sampled from her photos (denim, dune sand, blush, sky). Keep text short. When adding a section, give it its own `--bg-*` color that harmonizes with its photos and has enough contrast with the sections around it.

## Conventions you must follow
1. **Keep and update the `<!-- EDIT HERE: … -->` comments.** When you add a new editable block, give it its own `EDIT HERE` comment in plain, non-technical English. The owner navigates the file by searching for these.
2. **Copy existing patterns.** To add a gallery photo, blog card, CV line or offering, duplicate an existing sibling block and change only its content. Don't invent new class names when an existing one works.
3. **Images:** lowercase-with-dashes filenames, JPG, at most ~2000px on the long side. Resize or compress anything bigger (e.g. with Pillow, quality ~85). Always write a meaningful `alt`. Gallery images get `loading="lazy"`, the hero image does not.
4. **Colors and fonts** live in the `:root` CSS variables at the top of `<style>`. Change them there, not inline.
5. **The email address (currently anietta.weckauff@web.de) appears in two `mailto:` links and once as plain text in the Individual section**. Update all three.
6. **Blog posts:** to publish one, edit an `<article class="post">` and replace `<span class="soon">Coming soon</span>` with `<a class="soon link" href="…">Read essay →</a>`; copy an article for more. Keep the cards small: the blog should not dominate the page. If she wants full posts on this site, create `posts/slug.html` reusing the head, header and footer of `index.html`, with relative links back (`../index.html#writer`). Say first that this adds a second file.
7. **Responsive:** check that the change works at ~390px (phone) and ~1440px (desktop). The breakpoints are 900px and 720px.
8. **Facts:** don't invent biography details, awards, dates or quotes. If text is needed and she hasn't given it, write a clearly-marked placeholder and tell her.
9. **Accessibility:** keep alt text, keep button `aria-label`s, keep sufficient contrast, keep `prefers-reduced-motion` support.

## After every change
- Explain in one or two plain sentences what you changed and where (mention the `EDIT HERE` label if relevant).
- If you can, open `index.html` locally or screenshot it to check the result.
- Remind her that pushing/committing to `main` publishes the change to anietta.art within a minute or two.
