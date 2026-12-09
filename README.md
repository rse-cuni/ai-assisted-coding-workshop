# AI-assisted coding — hands-on site

Follow-along website for the AI-assisted coding workshop (RSE team, Charles University).

- `docs/` — the website (MkDocs Material)

The exercise materials are not in this folder. They live in
[rse-cuni/training-materials](https://github.com/rse-cuni/training-materials) under
`AI-Assisted-Coding-Workshop/`:

- `firstSteps/` — made-up plant growth data (Hands-on 1, `~/exercise_one`)
- `verifiableGoals/` — SVG sunset with a scorer (Hands-on 3, `~/exercise_three`)

Hands-on 2 (`~/exercise_two`) starts from an empty folder.

## Preview locally

```bash
uvx --with 'mkdocs-material>=9.6,<10' --from 'mkdocs>=1.6,<2' mkdocs serve
```

Then open http://127.0.0.1:8000.

## Publish on GitHub Pages

1. Push this folder to a GitHub repository (branch `main`).
2. In the repository: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Every push to `main` builds and publishes the site (`.github/workflows/pages.yml`).

## Before the workshop

Open points (`grep -rn "TODO" docs mkdocs.yml`):

- [ ] `AI-Assisted-Coding-Workshop/` pushed to `rse-cuni/training-materials`
- [ ] Whether `uv` is installed in the environment (Hands-on 3)
- [ ] How participants log in to GitHub to push (Hands-on 2, Part 6)
