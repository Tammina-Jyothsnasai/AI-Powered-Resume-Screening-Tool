# Setup, path fixes, and repository cleanup

## 1. Correct the launch command

The public repository lists `resume.py`; it does not list `main.py`. Use:

```bash
streamlit run resume.py
```

Keep the README launch command consistent with the actual entry-point file.

## 2. Fix machine-specific JSON paths

The current code loads JSON using absolute paths such as:

```python
load_json("C:/Users/.../data/jobs.json")
```

That path works only on the original computer. Prefer paths relative to the project:

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
DATA_DIR = BASE_DIR / "data"

job_data = load_json(DATA_DIR / "jobs.json")
internships = load_json(DATA_DIR / "internships.json")
hackathons = load_json(DATA_DIR / "hackathons.json")
```

Update `load_json()` to accept `Path` objects (Python's `open()` supports them).

## 3. `.idea` folder

`.idea` is PyCharm project configuration. It is not required to run the Streamlit application in VS Code. Remove it from Git if it contains only local IDE settings; keep any deliberately shared team configuration only if needed.

From the repository root, add these entries to `.gitignore`:

```gitignore
# Python
__pycache__/
*.py[cod]
.venv/
venv/
.env

# IDE
.idea/
.vscode/

# Uploaded/private resume files
resumes/*
!resumes/.gitkeep

# OS
.DS_Store
Thumbs.db
```

If you need an empty `resumes/` directory in Git, create `resumes/.gitkeep`.

If `.idea` is already tracked, `.gitignore` alone will not untrack it. Review first, then run:

```bash
git rm -r --cached .idea
git add .gitignore
git commit -m "chore: remove IDE-specific files"
```

## 4. Resume privacy

Do not commit actual people's resumes. If sample PDFs are needed, use synthetic or explicitly consented, anonymized examples. Check the repository history too if sensitive files were previously committed; deleting the current file does not erase older Git history.

## 5. Verify required data and assets

The current code references:
- `data/jobs.json`
- `data/internships.json`
- `data/hackathons.json`
- `assets/background.jpg`

Confirm each file exists and is committed if required. The repository listing shows `data/` and `resumes/`, but their contents should be checked locally. If the background image is optional, make the app handle its absence without breaking.

## 6. Run a local smoke test

1. Create and activate a virtual environment.
2. Install `requirements.txt`.
3. Run `streamlit run resume.py`.
4. Upload a non-sensitive sample PDF with selectable text.
5. Confirm the extracted text appears.
6. Confirm job matching works with a known keyword.
7. Search one domain for internships and hackathons.
8. Test a PDF with no extractable text and an unknown domain.
