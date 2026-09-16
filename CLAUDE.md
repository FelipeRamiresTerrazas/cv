# Instructions for Claude - CV Project

## Contact info
- Correct email: **framiresterrazas@gmail.com** (not felipe.agro.terrazas@gmail.com, that address is wrong, do not use it).
- Phone: +55 (19) 9 9969 2741
- Felipe has 7+ years of total professional experience (since 2019). Don't shorten this to match a job posting's minimum years requirement (e.g. a posting asking for "5+ years of Tableau" should not turn into "5+ years" in the summary) - it looks copy-pasted from the job description.

## Writing style
- Never use em dashes (—) or en dashes (–) anywhere in a CV, including date ranges. In LaTeX this means using a single `-` (e.g. "Jul 25 - Present"), never `--` or `---`, which render as en/em dashes and look AI-generated and ugly in the PDF.
- In prose (summary, bullets), also avoid dash-separated clauses like "practice from scratch -- Snowflake, dbt -- for a company"; use a comma, parentheses, or split into two sentences instead.
- Avoid lifting phrases directly from the job posting; rephrase using Felipe's own experience so the CV doesn't read as AI-tailored.

## Workflow
- CV variants live in `src/*.tex`, one file per tailored version; compiled PDFs go to `output/`.
- Compile with `pdflatex -interaction=nonstopmode -output-directory=build src/<file>.tex`, then copy the resulting PDF from `build/` to `output/`.
- Log every sent/drafted CV in `output/cv_usage_log.md` (date, PDF, source tex, company, role, notes, status).
- See `README.md` for the full repo structure and conventions.
