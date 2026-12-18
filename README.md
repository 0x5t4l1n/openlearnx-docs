# OpenLearnX docs

Source for https://openlearnx.w4nn4d13.in/, the documentation site for
[OpenLearnX](https://github.com/th30d4y/OpenLearnX).

```bash
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
mkdocs build --strict
```

Pushes to `main` build and deploy to GitHub Pages through `.github/workflows/docs.yml`.
