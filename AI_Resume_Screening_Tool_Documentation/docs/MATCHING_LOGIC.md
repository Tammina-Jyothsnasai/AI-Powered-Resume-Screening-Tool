# Current matching logic

The `match_jobs()` function in `resume.py` checks whether any comma-separated term from a job's `description` occurs as a substring in the extracted resume text, ignoring letter case.

It returns matching job titles only. It does not return a score, matched-skill list, ranking, or confidence value.

## Example

Resume: `I have experience with Python and SQL.`

Job description: `Python, Django, REST API`

The job is included because `python` occurs in the resume text.

## Edge cases to test

- Empty or whitespace-only description terms.
- Short terms that appear inside unrelated words.
- Synonyms and abbreviations.
- Repeated skills.
- Resume text with punctuation or line breaks.
- Empty PDF extraction result.

## Suggested next version

Normalize punctuation and whitespace; use a curated skill dictionary with aliases; return matched and missing skills; calculate `matched_required_skills / total_required_skills * 100` only if that explicit coverage metric is implemented and labelled accurately. Add tests before describing it as a feature.
