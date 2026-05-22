# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML/CSS project (Frontend Mentor "Recipe Page" challenge). There is no build system, package manager, or test framework.

### Running the project

Serve files with any static HTTP server from the workspace root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.html` in a browser.

### Project structure

- `index.html` — Main page (HTML + inline CSS)
- `assets/fonts/` — Local font files (Outfit, Young Serif)
- `assets/images/` — Favicon and omelette image
- `design/` — Reference design JPGs (desktop + mobile mockups)
- `style-guide.md` — Color palette and typography specs

### Notes

- No dependencies to install, no `package.json`, no build step.
- No automated tests or linting configured.
- Changes are validated visually by opening the page in a browser and comparing against the designs in `/design`.
