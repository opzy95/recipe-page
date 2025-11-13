# Copilot instructions — Recipe page (Frontend Mentor)

Purpose: Give AI coding agents the minimal, repository-specific context they need to make safe, useful edits to this static Frontend Mentor recipe page project.

Quick facts
- Tech: Plain HTML, CSS, static assets (images, local fonts). No build system, package manager, or JS framework present.
- Primary files: `README.md`, `README-template.md`, `design/index.html`, `indexs.html` (root preview), `style-guide.md`, and assets under `assets/` (images & fonts).

What to do first
- Read `design/index.html` and `indexs.html` to understand the target layout and the example content (see `assets/images/image-omelette.jpeg`).
- Consult `style-guide.md` for colors, spacing, and font choices before changing styles.

Conventions and constraints (explicit)
- This is a Frontend Mentor challenge: the `/design` folder contains static JPEG mockups you should match visually; do not delete the design files.
- All images and fonts are pre-optimized in `assets/`. Avoid resizing or recompressing unless improving fidelity and update all references.
- Local fonts are kept in `assets/fonts/` (e.g., `outfit`); prefer using the provided local font files rather than adding external CDNs unless asked.
- There is no build step — changes should generally be runnable by opening `indexs.html` or `design/index.html` in a browser.

Patterns and examples in this repo
- Image usage: `design/index.html` references `assets/images/image-omelette.jpeg` — when changing images, update src and keep alt text meaningful.
- Style guide: follow `style-guide.md` for color tokens and font-size guidance rather than inventing new tokens.

Editing rules for agents (do this, not that)
- Do: Make small, atomic changes with clear commit messages. Keep edits to a single feature/area per PR.
- Do: Preserve file names and relative paths. If you must rename a file (there are oddly-named files such as `indexs.html` and `index.html omlette`), update all references and ask the human reviewer.
- Don't: Introduce build tools, package files, or new frameworks without explicit approval from the repo owner.
- Don't: Remove assets from `assets/` or the `design/` folder — they are reference and required files for the challenge.

Developer workflows and quick commands
- Preview: open `indexs.html` or `design/index.html` in a browser or use a VS Code Live Server extension to preview changes.
- Deploy: standard static hosts are appropriate (GitHub Pages, Vercel, Netlify). No special build commands are needed.

Where to look next (high-value files)
- `design/index.html` — the design/example content for layout and images.
- `indexs.html` — root sample HTML to preview a simple implementation.
- `style-guide.md` — colors, fonts, and spacing guidance.
- `assets/images/` and `assets/fonts/` — assets you should reference, not delete.

If something is unclear
- Ask a human: clarify whether you may normalize filenames (there are duplicate/odd root files), or introduce tooling (linting, build) before adding them.

Commit message style
- Use short, conventional messages: `chore: add copilot instructions`, `fix: correct image path`, `feat: implement header styles`.

If you improve or add code
- Add a one-line note in `README.md` if you change how to preview or deploy the site (e.g., adding a dev dependency or build step).

End — ask the human for any gaps you hit (filenames to normalize, desired deployment, or whether to add a minimal CI/linting flow).
