# Resume Factory

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

A Claude Code workflow for tailoring LaTeX resumes to job descriptions. This repo is shared for **educational purposes** — specifically to demonstrate how `CLAUDE.md` can be used to build a specialized, repeatable workflow.

## Overview

Tell Claude Code to "tailor my resume" and paste in a job description. It will:

- Copy your main resume and tailor it to the job description
- Compile it to a PDF via `latexmk`
- Create a metadata file logging the company, position, date, job URL, recruiter contacts, and a change log of what was modified

## Getting Started

1. Replace the template resume in `resumes/factory/` with your own LaTeX resume
2. Modify `CLAUDE.md` to reflect your own conventions and preferences
3. Run Claude Code and say: `tailor my resume` with a job description

## Project Structure

```
resume_factory/
├── CLAUDE.md
├── resumes/
│   ├── factory/
│   │   └── main_YYYY-MM-DD.tex
│   └── [jd_name]/
│       ├── [jd_name]_meta.txt
│       ├── [jd_name]_YYYY-MM-DD.tex
│       └── [jd_name]_YYYY-MM-DD.pdf
```

Where `jd_name` follows the `company_role` convention (e.g., `intel_automation_engineer_1`).

## Requirements

- [Claude Code](https://github.com/anthropics/claude-code)
- A LaTeX distribution (e.g., [TeX Live](https://www.tug.org/texlive/)) with `latexmk`
