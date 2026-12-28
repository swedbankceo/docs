# Geometry Dash Engine

Documentation for the engine's functions is maintained in `Functions/` and
published as a MkDocs site.

## Run locally

Install Python 3, then from the repository root run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open the local URL printed by MkDocs. To check a production build:

```powershell
python -m mkdocs build --strict
```

## Publish with GitHub Pages

Push this repository to GitHub with a `main` branch, then set **Settings >
Pages > Build and deployment > Source** to **GitHub Actions**. The workflow
builds the site on pull requests and deploys it on pushes to `main`. It can
also be started manually from the Actions tab.

If the repository uses a different default branch, update the branch in
`.github/workflows/docs.yml`.
