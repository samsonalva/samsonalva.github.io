# CLAUDE.md — AI Assistant Guide for samsonalva.github.io

## Project Overview

This is a personal GitHub Pages site for **Samson Alva** (samson.alva@gmail.com), hosted at `https://samsonalva.github.io`. It is a static site served directly by GitHub Pages with no build step, framework, or external dependencies.

**Current state:** Early-stage / placeholder. The only content file is `index.html` with a single line of text (`Sup sup`). The repository is ready to be expanded with a full personal site.

---

## Repository Structure

```
samsonalva.github.io/
├── index.html          # Root landing page (currently a placeholder)
└── CLAUDE.md           # This file
```

Everything served from the repository root is publicly accessible at `https://samsonalva.github.io/<path>`.

---

## Technology Stack

| Layer     | Choice               |
|-----------|----------------------|
| Hosting   | GitHub Pages         |
| Build     | None (pure static)   |
| Framework | None (vanilla HTML)  |
| CSS       | None yet             |
| JS        | None yet             |
| CMS       | None                 |

There is no `package.json`, `Gemfile`, `_config.yml`, or any other configuration file. All files are served as-is.

---

## Development Workflow

### Local preview

Because there is no build step, you can preview the site with any static file server:

```bash
# Python (built-in, no install required)
python3 -m http.server 8080
# then open http://localhost:8080

# Node (if available)
npx serve .
```

### Editing content

Edit HTML files directly. There are no templates, partials, or preprocessors to worry about.

### Adding pages

Create a new `.html` file at the desired path. Example:

```
about.html        → https://samsonalva.github.io/about
projects/index.html → https://samsonalva.github.io/projects/
```

### Deploying

Push to the `main` branch (or `master`). GitHub Pages automatically serves the repository root. No CI/CD pipeline is configured.

```bash
git add <files>
git commit -m "descriptive message"
git push origin main
```

---

## Git Conventions

- **Default branch:** `main` (remote) / `master` (local alias — both point to the same history)
- **Feature branches:** Follow the pattern `claude/<description>-<id>` for AI-assisted branches
- **Commit messages:** Plain English, imperative mood (e.g., `Add about page`, `Fix broken link`)
- **No force-pushes** to `main`/`master`

---

## Coding Conventions

Since the project is vanilla HTML/CSS/JS, follow these conventions when adding code:

### HTML
- Use HTML5 doctype: `<!DOCTYPE html>`
- Include `<meta charset="UTF-8">` and a `<meta name="viewport" ...>` tag
- Use semantic elements (`<header>`, `<main>`, `<footer>`, `<nav>`, `<article>`, `<section>`)
- Keep markup clean and minimal — no unnecessary wrapper divs

### CSS
- Prefer inline `<style>` or a single `styles.css` in the root until complexity warrants more
- Mobile-first responsive design
- No CSS frameworks required; vanilla CSS is preferred for simplicity

### JavaScript
- Vanilla JS only unless a specific library is clearly justified
- Place `<script>` tags at the bottom of `<body>` or use `defer`
- No bundlers or transpilers

---

## Key Files Reference

| File          | Purpose                              |
|---------------|--------------------------------------|
| `index.html`  | Root page served at `/`              |
| `CLAUDE.md`   | AI assistant guide (this file)       |

---

## What to Do When Asked to Expand the Site

When building out the site, a typical personal GitHub Pages site includes:

1. **`index.html`** — Landing/home page with name, brief bio, links
2. **`about.html`** (or `about/index.html`) — Extended biography
3. **`projects.html`** — Portfolio / project showcase
4. **`contact.html`** — Contact form or links (email, LinkedIn, GitHub)
5. **`styles.css`** — Shared stylesheet
6. **`assets/`** — Images, fonts, icons

Always ask the owner for content preferences (design style, color palette, bio text, projects to feature) before generating significant HTML, since this is a personal site.

---

## Important Notes for AI Assistants

- **No build step exists.** Do not add `package.json`, bundlers, or frameworks unless explicitly requested.
- **No secrets or credentials** should ever be committed to this repository (it is public).
- **Keep it simple.** The owner started with a two-word placeholder — prefer minimal, readable solutions over complex ones.
- **GitHub Pages limitations:** No server-side code (no PHP, Python backends, etc.). Everything must be static. For dynamic features, use client-side JS or external APIs.
- **Branch discipline:** Always develop on the designated feature branch and push there. Never push directly to `main`/`master` without instruction.
