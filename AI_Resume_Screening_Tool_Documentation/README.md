# AI-Powered Resume Screening Tool

A Python and Streamlit application that reads PDF resumes, extracts text, and checks that text against job-description keywords to display matching job opportunities. It also supports domain-based filtering of internship and hackathon records.

> **Implementation note:** This documentation reflects the current `resume.py` implementation. The current matching logic is keyword/substring matching, not a trained machine-learning model or semantic NLP model. The project can be extended with a richer skill taxonomy and semantic matching later.

## Project at a glance

| Area | Current implementation |
|---|---|
| Interface | Streamlit |
| Language | Python |
| Resume input | PDF |
| PDF text extraction | PyPDF2 |
| Job/opportunity data | JSON files |
| Job matching | Comma-separated keywords + case-insensitive substring checks |
| Opportunity filtering | Domain substring filtering |
| Dependencies | See `requirements.txt` |

## Features

- Upload a PDF resume.
- Extract and preview text from its pages.
- Compare extracted resume text with comma-separated terms in job descriptions.
- Display matching job details from the job data.
- Search internship and hackathon records by domain.
- Show a fallback list of the first three jobs when no keyword match is found (current behaviour).

## How the application works

1. A user uploads a PDF through Streamlit.
2. The application saves the uploaded file in the `resumes/` folder.
3. `PyPDF2.PdfReader` reads the PDF pages and collects extractable text.
4. The application loads job records from `jobs.json`.
5. For each job, its `description` is converted to lowercase and split on commas.
6. Each term is checked as a substring of the lowercased resume text.
7. Matching job titles are displayed. If there are no matches, the current code displays the first three job records as fallback recommendations.
8. A domain entered by the user is checked against the `domain` field in internship and hackathon JSON records.

![Application workflow](assets/workflow.svg)

## Skill / keyword extraction: what the code currently does

The current code does **not** yet have a dedicated skill-extraction function, named-entity recognizer, trained NLP model, or predefined skill dictionary. Instead, it treats comma-separated phrases in each job's `description` as keywords and checks whether each phrase appears in the resume text.

Example:
- Job description field: `Python, SQL, Machine Learning`
- Resume text contains: `Developed projects using Python and SQL`
- Terms found: `Python`, `SQL`
- The job is included because at least one term matches.

This is a simple baseline. It can miss synonyms (for example, `ML` versus `Machine Learning`), variations (for example, `scikit-learn` versus `sklearn`), and skills expressed in context. It can also produce false matches when a short keyword appears inside an unrelated word.

## Matching algorithm

Current logic in `match_jobs()`:

```python
def match_jobs(resume_text, job_data):
    matches = []
    for job in job_data:
        skills = [s.strip() for s in job["description"].lower().split(",")]
        if any(skill in resume_text.lower() for skill in skills):
            matches.append(job["title"])
    return matches
```

In plain language:
- Convert each job description to lowercase.
- Split the description at commas.
- Remove extra spaces around each keyword.
- Check whether at least one keyword occurs anywhere in the resume text.
- Add the job title if a keyword is found.

**Important:** This is a binary inclusion check, not a percentage match score. The current code does not calculate TF-IDF, cosine similarity, weighted skill coverage, or a machine-learning prediction.

## Sample input and output (illustrative)

The following is a documentation example to explain the current matching rule. It is not a screenshot or a recorded execution from the repository.

**Sample resume text**
```text
Skills: Python, SQL, Machine Learning
Project: Built a data analysis application using Python.
```

**Sample job data**
```json
[
  {
    "title": "Junior Python Developer",
    "company": "Example Technologies",
    "location": "Remote",
    "salary": "Not specified",
    "description": "Python, Django, REST API"
  },
  {
    "title": "Frontend Developer",
    "company": "Example Labs",
    "location": "Hyderabad",
    "salary": "Not specified",
    "description": "React, CSS, JavaScript"
  }
]
```

**Expected result using the current matching rule**
```text
Matched job:
- Junior Python Developer

Not matched:
- Frontend Developer
```

Only the first job has a keyword (`Python`) present in the sample resume text. In the running application, replace the example records with the actual JSON structure and values used by your project.

## Data files and configuration

The current code expects these files:
- `data/jobs.json`
- `data/internships.json`
- `data/hackathons.json`

The current `resume.py` uses absolute paths from a specific computer for these JSON files. This will fail on another machine. Use project-relative paths instead (see `docs/SETUP_AND_CLEANUP.md`).

The current README previously mentioned `main.py`, but the visible repository file list contains `resume.py` and not `main.py`. Unless you add a real `main.py`, launch the current app with:

```bash
streamlit run resume.py
```

## Installation and run

```bash
git clone https://github.com/Tammina-Jyothsnasai/AI-Powered-Resume-Screening-Tool.git
cd AI-Powered-Resume-Screening-Tool

python -m venv .venv
```

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Run:
```bash
streamlit run resume.py
```

If the app reports missing JSON files or a missing background image, check the paths and required files described in `docs/SETUP_AND_CLEANUP.md`.

## Repository structure (recommended)

```text
AI-Powered-Resume-Screening-Tool/
├── assets/
│   └── background.jpg              # only if used by the app
├── data/
│   ├── jobs.json
│   ├── internships.json
│   └── hackathons.json
├── docs/
│   ├── MATCHING_LOGIC.md
│   ├── SETUP_AND_CLEANUP.md
│   └── SCREENSHOT_GUIDE.md
├── resumes/                        # do not commit private resumes
├── .gitignore
├── README.md
├── requirements.txt
└── resume.py
```

![Matching logic](assets/matching_logic.svg)

## Limitations and responsible use

- **Keyword-only matching:** Does not understand meaning, context, or equivalent skills.
- **No actual match percentage:** A job is included if any keyword appears; the app does not rank by a calculated score.
- **PDF extraction quality:** Scanned/image-only PDFs may produce little or no text without OCR.
- **Formatting differences:** Tables, columns, headers, and unusual layouts can affect extracted text.
- **No validation of skill proficiency:** Mentioning a skill does not prove practical ability.
- **Fallback recommendations:** When no job matches, the first three jobs are shown. These should be labelled clearly as fallback suggestions, not matches.
- **Privacy:** Resumes contain personal information. Do not commit real candidate resumes or expose uploaded files publicly.
- **Human review:** The tool should support recruiters, not make automatic hiring/rejection decisions. Review candidates fairly and check outputs manually.

## Future improvements

1. Add a curated skill dictionary with aliases and multi-word phrases.
2. Normalize text and skill variants before matching.
3. Calculate a transparent skill-coverage score and show matched/missing skills.
4. Add semantic matching (for example, TF-IDF with cosine similarity) only after implementing and evaluating it.
5. Add OCR support for scanned resumes.
6. Add file size/type checks, safe temporary storage, and deletion after processing.
7. Add unit tests for PDF extraction, keyword normalization, and matching.
8. Add sample, anonymized resumes and reproducible test cases.

## Author

**Jyothsna Sai**  
- GitHub: https://github.com/Tammina-Jyothsnasai
- LinkedIn: https://www.linkedin.com/in/tammina-jyothsna-sai-1b0000334/

---

### Accuracy of this documentation

The algorithm description above is based on the current public `resume.py` implementation. Update this README whenever the code changes. Do not claim semantic AI, machine-learning prediction, or match percentages unless those features are implemented and tested.
