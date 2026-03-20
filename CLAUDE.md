# Conventions

- JD = job description
- JD name = company_role, e.g., "intel_automation_engineer_1"
- Main resume = the most recent latex file in `resumes/factory/`
- '*' = required

## Change Log Convention

**Rules:**
- DO NOT remove or edit old logs

**Format:**
- YYYY-MM-DDTHH:mm:ss - [Your Header]:
    - [explain the changes you made]

**Example:**
- 2026-03-19:17:38:03 - Skills:
    - Reordered to lead with C (relevant to microelectronics/embedded systems)
    - Added "(test automation)" label to Playwright

## [JD Name]_meta.txt Convention

- company_name*: str
- position_name*: str
- applied_at*: YYYY-MM-DD
- job_id*: str
- URL*: str
- contacts: e.g.,
    - John Doe, LinkedIn: https://linkedin.com/in/johndoe, email: john.doe@email.com
    - Mary Sue, LinkedIn: https://linkedin.com/in/marysue, email: mary.sue@email.com
---
- Claude Change Log*:
[follow the Change Log Conventions]

# Project Structure

Resume Factory/
├── resumes/
│   ├── factory/
│   │   └── main_YYYY-MM-DD.tex
│   └──[JD Name]/
│       ├── [JD Name]_meta.txt
│       ├── [JD Name]_YYYY-MM-DD.tex
│       └── [JD Name]_YYYY-MM-DD.pdf

# Tailor Guidelines

DO NOT:
- fabricate experience

DO:
- adjust keywords to match the JD
- reorder bullet points

# Workflow

When I ask you to "tailor my resume" and provide a JD, please:
1. copy my "main resume" and "tailor" it to the provided JD
2. compile it to a .pdf using `latexmk -pdf <filename>.tex`
3. clean up build files with `latexmk -c <filename>.tex`

Only after you're done tailoring:
- add [JD Name]_meta.txt
- ask for all required information that's not already provided in the JD.