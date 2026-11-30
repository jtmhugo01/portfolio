# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal portfolio site: one static, hand-written page (`index.html`) with inline CSS and JS. No framework, package manager, build step, linter or tests.

## Deploying

The site is published by GitHub Pages from the root of the `main` branch of `github.com/jtmhugo01/portfolio`. It is served at https://jtmhugo01.github.io/portfolio/. Pushing to `main` triggers a rebuild, usually within a minute:

```powershell
git push
```

Check the latest Pages build:

```powershell
gh api repos/jtmhugo01/portfolio/pages/builds/latest --jq .status
```

Preview locally by opening `index.html` in a browser. No server is needed, because the page loads nothing from the repo itself.

## Structure of index.html

- **Fragment, not a full document.** It starts at `<title>` and has no `<!doctype>`, `<html>`, `<head>`, charset or viewport meta, because it began as a Claude artifact. GitHub Pages serves it as-is, so add that wrapper before relying on mobile layout.
- **Theming.** Colors are CSS custom properties on `:root`. Dark values are defined twice: under `prefers-color-scheme: dark` (guarded by `:root:not([data-theme="light"])`) and under `:root[data-theme="dark"]`. Change both together. No theme toggle exists yet.
- **Fonts.** Bricolage Grotesque (display), Instrument Sans (body) and JetBrains Mono (labels) load from Google Fonts. They are referenced through the `--display`, `--body` and `--mono` variables.
- **Layout.** `.wrap` is a two-column grid with a sticky `aside.side` (identity, nav, contact) and `main` (intro and facts, `#work`, `#experience`, `#skills`, `#now`). Breakpoints are at 860px (one column, nav hidden) and 560px (facts, skills, project and experience rows stack).
- **Nav counts.** The nav shows hand-written counts (`<span>04</span>`, `<span>03</span>`). Update them when you add or remove projects or experience rows.
- **Script.** The only JS is the email Copy button. It uses the Clipboard API and falls back to selecting the text.

## Content status

Most of the text is still template placeholder content for a fictional "Sam Okafor": the name, `hello@samokafor.dev`, the stats, projects, employers and dates. The social links point to site homepages, and the project title links all go to `#work`. Replace these with the owner's real details rather than editing around them.

## Git

Commits are authored as `jtmhugo01`. The `.gitignore` already covers `node_modules/`, common build outputs (`dist/`, `build/`, `.next/`, `out/`) and `.env*`, in case a framework is added later.
