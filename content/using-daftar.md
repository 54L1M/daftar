---
title: "Using Daftar"
description: "Setup guide and complete feature reference for Daftar"
author: "Daftar"
date: 2025-01-01
sources:
  - hugo-study
tags:
  - guide
weight: 1
---

## 1 Overview

### 1.1 What is Daftar

Daftar (دفتر) means _notebook_ in Persian. It is a Hugo theme built for long-form study notes and personal documentation.

Each markdown file in `content/` becomes a **tab** in the top navigation bar. Inside each file, `##` headings become collapsible chapters in the sidebar and `###` headings become individual pages you flip through with the arrow keys or the Prev / Next buttons at the bottom.

#### 1.1.a

this ish asdolahfok

The sidebar and paged view are built automatically from your headings — you never write navigation by hand.

### 1.2 Quick Start

**Prerequisites:** Hugo v0.111 or later (extended build recommended).

```bash
# clone or copy the hugo-study folder, then:
cd hugo-study
hugo serve          # dev server at localhost:1313
```

Add a new section tab:

```bash
hugo new my-topic.md
```

Then open `content/my-topic.md`, fill in the front matter, and start writing.

### 1.3 Project Layout

```
hugo-study/
├── content/            ← your .md files go here
├── layouts/
│   ├── _default/
│   │   ├── baseof.html     page shell (topbar, sidebar, footer)
│   │   └── single.html     article wrapper
│   ├── partials/
│   │   ├── head.html       <head> — CSS, MathJax, Fuse.js
│   │   ├── topbar.html     top navigation bar
│   │   └── scripts.html    all client-side JS
│   ├── index.html          home page (redirects to first section)
│   └── index.json          search index template
├── static/themes/      ← CSS theme files (do not edit)
└── hugo.toml           ← site config
```

## 2 Writing Content

### 2.1 Front Matter

All keys are optional except `title`. Unset keys are simply not rendered.

```yaml
---
# ── Identity ──────────────────────────────────────────────
title: "My Section Title" # top nav tab label and page <h1>
description: "One-line summary" # subtitle under the title + <meta description>
author: "Your Name" # shown in the byline
date: 2025-09-01 # creation date shown in the byline (YYYY-MM-DD)
lastmod: 2025-10-15 # last-modified date (used by Hugo, not displayed)

# ── Publishing ────────────────────────────────────────────
draft: false # true → excluded from builds unless --buildDrafts
weight: 1 # tab order in the top nav (lower number = further left)

# ── Content metadata ──────────────────────────────────────
sources: # cited sources, rendered as <code> chips in the byline
  - textbook-name
  - lecture-slides
tags: # topic labels, rendered as small chips under the byline
  - mathematics
  - calculus
---
```

Hugo also recognises `slug` (custom URL path) and `url` (fully overrides the page URL), but those are rarely needed for notes.

### 2.2 Heading Structure

The heading levels have a specific role:

| Level    | Role                                           | Effect                                 |
| -------- | ---------------------------------------------- | -------------------------------------- |
| `# H1`   | Do not use — set title in front matter instead | —                                      |
| `## H2`  | Chapter                                        | Collapsible group in the sidebar       |
| `### H3` | Subsection                                     | Becomes its own page in the paged view |

Each `###` subsection is one screen of content. The Prev / Next buttons at the bottom and the ← → arrow keys navigate between subsections. Sidebar links jump directly to any subsection.

Content that appears before the first `###` heading is silently dropped by the paged view — start with `##` then `###` immediately.

### 2.3 Math

MathJax is loaded on every page. Use standard LaTeX delimiters:

Inline math: `$E = mc^2$` renders as $E = mc^2$.

Display math:

```
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

### 2.4 Code Blocks

Hugo renders fenced code blocks as plain `<pre><code>` (syntax highlighting is disabled so the active theme controls the look):

````
```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```
````

### 2.5 Other Markdown

Standard Goldmark Markdown is supported: **bold**, _italic_, `inline code`, [links](#), blockquotes, ordered and unordered lists, tables, and horizontal rules. Raw HTML is also allowed inside `.md` files (`unsafe = true` in `hugo.toml`).

## 3 Configuration

### 3.1 Changing the Theme

Open `hugo.toml` and change `defaultTheme`:

```toml
[params]
  defaultTheme = "quarto"   # quarto | folio | mutegold | deepdive
```

Rebuild or restart `hugo serve` for the change to take effect.

### 3.2 Available Themes

| Name       | Character                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------- |
| `quarto`   | Warm cream, oxblood accent. Literata + Atkinson Hyperlegible. Best for long reading sessions. |
| `folio`    | Paper editorial, muted tones. Cormorant + Spectral + Plex Mono.                               |
| `mutegold` | Dark amber. Newsreader + Manrope. Good for night study.                                       |
| `deepdive` | Charcoal / bronze / teal. Lora + Inter. High contrast dark.                                   |

### 3.3 Site Identity

```toml
title       = "Daftar"         # browser tab title
[params]
  brandName   = "DAFTAR"       # large logo text in the top-left
  brandIssue  = "Notes<br>2025–26"  # small subtitle next to the logo (HTML allowed)
```

### 3.4 Deploying

```bash
hugo build              # outputs to public/
```

`public/` is a self-contained static site. Drop it on any static host (Netlify, GitHub Pages, Cloudflare Pages, a plain nginx server).

If your site lives at a subpath (e.g. `https://example.com/notes/`), set:

```toml
baseURL = "https://example.com/notes/"
```

## 4 Features

### 4.1 Search

Press **⌘K** (or **Ctrl+K**) to focus the search bar. Fuse.js searches across all sections by heading title and chapter name. Results link directly to the matching subsection — clicking one navigates there and the paged view scrolls to the right page.

The search index is generated at build time as `/index.json`. It is loaded on demand the first time the search input is focused.

### 4.2 Zen Mode

Click the **Zen** button in the top-right or press **Z** to enter distraction-free reading mode. The topbar, title, and byline are hidden and the content is centered. Press **Z** again or click **Exit Zen** to return.

Zen state persists across page navigation via `localStorage`.

### 4.3 Keyboard Navigation

| Key             | Action                |
| --------------- | --------------------- |
| `→`             | Next subsection       |
| `←`             | Previous subsection   |
| `Z`             | Toggle Zen mode       |
| `⌘K` / `Ctrl+K` | Focus search          |
| `Esc`           | Close search dropdown |

### 4.4 Mobile

The sidebar is hidden on small screens. Tap the hamburger icon (☰) in the top-left to open it. Tap outside to close.
