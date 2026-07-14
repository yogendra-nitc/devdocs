# Devdocs — Personal Learning Site

A GitHub Pages site for personal dev documents.
Write notes in Markdown → push → site updates automatically.

---

## Setup (one time only)

1. Create a new GitHub repo (e.g. `devdocs`)
2. Upload all these files to the repo root
3. Go to **Settings → Pages → Source: Deploy from branch → main**
4. Your site is live at `https://YOUR-USERNAME.github.io/devdocs/`

If the repo name is `YOUR-USERNAME.github.io`, set `baseurl: ""` in `_config.yml`.
Otherwise set `baseurl: "/devdocs"` (your repo name).

---

## Adding a new topic (e.g. DSA)

**Step 1** — Add to `_data/topics.yml`:
```yaml
- id: dsa
  label: DSA
  url: /dsa/arrays/introduction
  chapters:
    - title: Arrays
      pages:
        - title: Introduction
          url: /dsa/arrays/introduction
```

**Step 2** — Create the file `dsa/arrays/introduction.md`:
```markdown
---
layout: default
title: Arrays Introduction
topic: dsa
chapter: Arrays
---

Your content here...
```

That's it. The header tab and sidebar link appear automatically.

---

## Markdown formatting cheatsheet

| What | How |
|------|-----|
| Code block | ` ```java ... ``` ` |
| Inline code | `` `code` `` |
| Blue note box | `<div class="note">text</div>` |
| Yellow warning | `<div class="important">text</div>` |
| Interview Q&A | See sample files |
| Section heading | `## Heading` |
| Sub-heading | `### Sub-heading` |
| Bold | `**text**` |
| Table | standard markdown table |

---

## File structure
```
devdocs/
├── _config.yml          ← site title, baseurl
├── _data/
│   └── topics.yml       ← ALL navigation defined here
├── _layouts/
│   └── default.html     ← the W3Schools layout (don't touch)
├── assets/css/
│   └── style.css        ← visual styling
├── index.md             ← home page
├── python/
│   └── basics/
│       └── variables.md
└── springboot/
    └── basics/
        └── annotations.md
```

---
## Command to execute ##
bundle exec jekyll serve --config _config.yml,_config_local.yml