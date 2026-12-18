# AGENTS.md

Guidance for AI coding agents — OpenCode, Codex, Claude Code, or any other harness — working in the `ethos-protocol` repository.

## Read CONTRIBUTING.md first

[CONTRIBUTING.md](CONTRIBUTING.md) is the authoritative contribution policy for this repository, including its rules on responsible AI use.
Read it before making any change.
This file adds agent-focused, harness-neutral guidance for working on the site; it must never contradict `CONTRIBUTING.md`, and where the two disagree, `CONTRIBUTING.md` wins.

## Project overview

This repository is the source for [ethos-protocol.ai](https://ethos-protocol.ai), the informational site for the ETHOS Protocol, stewarded by the Organization for Ethical Source (OES).

- The site is built with Hugo and deployed by Netlify.
- There is no theme, no submodule, and no JavaScript build step; every layout, partial, and stylesheet lives in this repository.
- `hugo.toml` is the site configuration.
- `.netlify.toml` pins the deployed Hugo version (0.171.2) and builds with plain `hugo`, publishing `public/`.
- `buildFuture = true` and `enableGitInfo = true` are set in `hugo.toml`.
- The site is English-only and has no blog; every content page is standalone.

## Repository map

| Path | What it is |
|---|---|
| `hugo.toml` | Site configuration: base URL, title, tagline, `buildFuture`, `enableGitInfo`, and the `security.allowContent` allowlist that permits HTML content files. |
| `content/` | The site's pages. `content/_index.html` is the homepage; `faq.md`, `bibliography.md`, `resources.html`, and `contact.html` are standalone pages. Markdown and HTML pages alike use TOML (`+++`) front matter; `security.allowContent` allows raw-HTML bodies, so do not convert pages between formats casually. |
| `layouts/baseof.html` | The shared HTML shell: `<head>` metadata, OpenGraph tags, stylesheet links, the header and footer partials, and the `main` block that every other layout fills. |
| `layouts/index.html` | Homepage template. |
| `layouts/single.html`, `layouts/list.html`, `layouts/section.html` | Templates for single pages, list pages, and section pages; each renders the page's content inside the `baseof.html` shell. |
| `layouts/_partials/header.html`, `layouts/_partials/footer.html` | Site navigation and footer, shared by every page. `_partials/` (with the underscore) is the partials directory in current Hugo — the prefix is intentional, not a typo to fix. |
| `layouts/version/` | Output templates for a `version` section: `single.html`, `single.markdown.md`, `single.asciidoc.adoc`, and `single.plaintext.txt`. No `version` content exists in the repository yet, so these templates currently produce nothing; treat them as scaffolding, not live output. |
| `static/css/` | Hand-written stylesheets served verbatim: `main.css` and `fonts.css`. |
| `static/fonts/` | Self-hosted Lato TTF files referenced by `fonts.css`. |
| `static/images/` | Site images: logos, favicons, the OpenGraph image, and diagrams referenced from content. |
| `static/share/` | Downloadable PDFs linked from site pages. |
| `GOVERNANCE.md`, `CODE_OF_CONDUCT.md`, `LICENSE.md` | Project governance, conduct, and licensing (Hippocratic License 3.0). Governance changes are human-authored only; see "Responsible AI use" in `CONTRIBUTING.md`. |
| `public/` | Generated build output, gitignored. Never edit it; edit the source files instead. |

## Making changes

### Small, reviewable changes only

The best contribution is the smallest change that solves the problem.
Large, sweeping changes are strongly discouraged and are likely to be closed without much review; scope them with a maintainer first.

- Write as little code as possible.
- Reuse the existing layouts, partials, and styles before adding new ones.
- Do not introduce dependencies, build steps, or speculative abstractions.
- Keep the code footprint small.
  This rule is about code; it does not cap the length of written content such as articles or FAQ answers.

### Preserve published material

Published URLs, heading anchors, downloads, and referenced assets are load-bearing; data preservation matters in this repository.

- Check what links to a file — from other pages, from the navigation in `layouts/_partials/header.html`, and from the footer — before moving, renaming, or deleting it.
- If a URL must change, keep the old address working: Hugo's `aliases` front matter generates redirect pages that Netlify serves, and the change should verify that the old URL still resolves.
- Treat any change that makes material disappear from the site — a file move, a rename, a template change, a configuration change — as a removal.
  Removal requires a valid, documented reason and explicit maintainer consent.
  Implicit deletion or purging, especially by an autonomous agent, is forbidden.

### Respect the working tree

- Inspect the working tree (`git status --porcelain`) before editing or staging, and preserve contributor work already in progress.
- Do not run `git reset` without permission.
- When asked to commit what is already staged, stage nothing further: a directory-wide `git add` can capture unrelated in-progress work.

### Writing style

- Use one sentence per line in Markdown files you write or edit.
  Consecutive lines render as one paragraph; do not reflow untouched paragraphs.
- Follow the code style rules in `CONTRIBUTING.md` (spaces for indentation, alphabetized properties, `alt` attributes on images, WCAG AA contrast, and the rest).

## Verifying changes

Verify from a fresh build, never from `public/`, which can hold stale output from an earlier build.

```bash
# Development server at http://localhost:1313/
hugo server -D

# Verification build into a fresh, throwaway destination
hugo --destination /tmp/site-check
```

- A successful build is necessary but not sufficient.
  Inspect the rendered pages your change affects: links resolve, heading anchors still work, downloads still download, and OpenGraph metadata is still correct.
- The deployed Hugo version is pinned in `.netlify.toml`.
  Check your change with a local build, and if it depends on behavior newer than the pin, say so and propose updating the pin rather than assuming it.
- For visual changes, check the affected pages at desktop and mobile widths and keep contrast within the WCAG targets in `CONTRIBUTING.md`.
- The form on `content/contact.html` is a Netlify form (`data-netlify="true"`); Netlify registers its fields at deploy time, so changes to the form take effect only after a deployment, and the form must keep its `name` attribute.

## Git conventions

- **Never run `git commit`, `git push`, or `git merge`.**
  The human executes these; draft and present instead.
- **Commit message format**: `<gitmoji> <component>: <summary>` on the subject line, with the body explaining **why** the change was made — the problem, the decision, the alternative considered — rather than restating the diff.
  Wrap technical identifiers, file paths, and layout names in backticks.
- **Sign-off**: suggest `git commit --signoff` for the DCO; never write `Signed-off-by` by hand in the message text.
- **AI trailer**: when AI assisted with the work, include an `Assisted-by:` trailer in the commit message, as described in `CONTRIBUTING.md`.
- Draft the commit message, present it, and let the human run the commit.

## GitHub actions

All publishing is human-controlled.

- Default to handing the human the exact payload, diff, or command.
- If the human asks the agent to perform a mutating GitHub API call — through `gh`, the GitHub MCP server, or otherwise — show the exact action and the final text first, and get explicit approval for that specific call before executing it.
  Being asked to make a change is a task assignment, not approval of the payload.
- Approval never carries forward: each mutating call needs its own approval.
- Any AI-generated text posted to GitHub — issues, pull requests, comments, and reviews — carries the disclosure described in `CONTRIBUTING.md`.
- Read-only operations need no approval.
