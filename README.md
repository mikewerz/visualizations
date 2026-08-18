# Visualizations

A collection of standalone interactive technical visualizations published with GitHub Pages.

## Structure

```text
visualizations/
├── index.html
├── .nojekyll
└── agentic-engineering/
    └── index.html
```

## Local preview

From the repository root:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Adding another visualization

1. Create a folder, for example `postgres-hot-updates/`.
2. Put that visualization in `postgres-hot-updates/index.html`.
3. Add a card to the root `index.html` using a relative link such as `./postgres-hot-updates/`.
4. Commit and push.

GitHub Pages will publish the updated static files from the configured publishing branch/folder.
