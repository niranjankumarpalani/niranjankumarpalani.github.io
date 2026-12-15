# Portfolio site: working rules for Claude Code

This repo is the GitHub Pages site https://niranjankumarpalani.github.io/ (one self-contained `index.html`, branch `main`).

## Keep token use low
- Use Sonnet as the main model. Run `/model sonnet`, then `/advisor opus` so Opus is only consulted for the plan, a repeated error, and a final check. Turn it off with `/advisor off`. (Experimental; needs a paid plan or API.)
- Small jobs such as searching the file go to the `Explore` agent (Haiku), defined in `.claude/agents/Explore.md`.
- `index.html` is about 46 KB. Do not read it whole to change one section: search for the section id (`#rows`, `#cases`, `#kz`, `#tl`), then read only that range and use small targeted edits.
- Start a new session for each separate task instead of continuing a long one.

## Rules for the page
- Keep it one file with no build step.
- Keep the SEO and Open Graph tags in `<head>` (description, og:type, og:title, og:description, og:url).
- The line-balancing lab uses sample data and must stay labelled as an illustrative example.
- Do not add client names or figures that are not already on the page.
- Theme preference is stored in localStorage key `nkp-theme`; keep it.

## Before pushing to `main`
- Open the page at desktop width and at 390 px, in light and dark: no console errors and no horizontal scroll.
- Use a clear commit message. After the push, check the live URL shows the change (Ctrl+F5 if the old version appears).
