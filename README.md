# Conjure Docs

Public player and administrator documentation for the Conjure Minecraft plugin.

## Local preview

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open `http://127.0.0.1:8000/`.

## Publish

Push to `main`. GitHub Actions runs a strict build and publishes the result to the
`gh-pages` branch. In the repository's Pages settings, choose **Deploy from a
branch**, select `gh-pages`, and use the `/ (root)` folder.
