# Copilot instructions for this repository

Purpose
- Quickly orient AI coding agents to the project's structure, conventions, and safe-change patterns so they can make small, correct edits without breaking the site.

Big picture
- This is a single-page, static portfolio delivered by `index.html` and `img/` assets.
- Styling is provided via CDN Tailwind (`<script src="https://cdn.tailwindcss.com"></script>`) and a few inline CSS rules in `index.html`.
- All interactive behavior is implemented in-page with vanilla JavaScript inside `index.html` (no build step, no bundler).

Key files / locations to inspect
- index.html — entire app (layout, styles, JS, and `projectData` object). Example: the project gallery is driven by `projectData` inside the bottom `<script>`.
- img/ — place image assets here and reference them from `projectData`.

Essential patterns and examples
- Project data lives in a JS object `projectData` inside `index.html`. Edit images or descriptions here to change card/modal content. Example:

```js
projectData['project-1'] = {
  title: '🎮 貪吃蛇創作',
  images: ['img/A1.jpg'],
  currentIndex: 0,
  tags: ['JavaScript', 'HTML Canvas'],
  desc: `...`
}
```

- Card ↔ Modal flow: cards use `onclick="openModal('<id>')"` and images are initialized on `window.onload`. Key functions: `changeCardImage(event, projectId, direction)`, `openModal(projectId)`, `changeModalImage(direction)`, and `updateModalImageDisplay()`.
- Image edits: add files to `img/` and update the `images` arrays in `projectData`. Keep filenames exact and relative to repo root (e.g., `img/A2_1.jpg`).

Developer workflows (how to test changes)
- Local preview (no build step): open `index.html` in a browser. For a local HTTP server (recommended to avoid CORS issues), run:

```powershell
# From repository root
python -m http.server 8000
# then open http://localhost:8000/index.html
```
- Use the VS Code Live Server extension or any lightweight static server. There are no tests or CI scripts in this repo.

Project-specific conventions
- Keep content language and tone consistent (Traditional Chinese used throughout). Preserve existing phrasing when making copy edits unless instructed otherwise.
- Minimal, incremental changes only: this repo is a personal resume — prefer non-destructive PRs and small commits.
- Avoid introducing build tooling, transpilers, or frameworks unless the maintainer explicitly requests them.

Integration points & external deps
- Tailwind CDN and Google Fonts are loaded from external CDNs in `index.html`.
- No server-side or API keys are present in this repo. Any addition of secrets or API calls must be coordinated with the repo owner.

When you edit as an AI
- Make minimal edits and include an explicit short rationale in the PR description.
- Run a local preview and verify the modal/image behavior (open several cards, navigate modal arrows, press ESC to close) before submitting changes.
- If adding images, ensure filenames are consistent, reasonably sized (web-friendly), and placed in `img/`.

If anything is unclear
- Ask for the intended content language, preferred image filenames, and whether the owner wants to keep the single-file structure or migrate to a multi-file app.

Contact
- Author contact is present in the footer of the site (cindyyen1017@gmail.com). Use PR comments for implementation questions.
