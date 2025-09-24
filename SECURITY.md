# Security Policy

## Supported branches
- **main** — actively maintained. All fixes land here via pull requests.

## Scope (what this repo does / does not do)
- Coursework repo for DATA3406 Assignment 2 (Kaggle steps dataset).
- No production systems, no external services, no credentials should be stored here.
- **Prohibited:** PII, API keys, tokens, secrets of any kind.

## Reporting a vulnerability
If you find a security issue (e.g., exposed credentials, unsafe data handling, vulnerable dependency):
1. **Do not open a public Issue.**
2. Email the maintainers privately: `rpet2272@sydney.edu.au` with subject **[SECURITY]**.
3. Include: steps to reproduce, affected files/paths, and suggested fix if known.

> If email is not possible, create a **private** security advisory  or ping a maintainer on Whatsapp to coordinate.

## Disclosure & timelines
- We’ll acknowledge within **2 business days**.
- We aim to assess and patch within **7 days**, prioritising high-severity issues.
- We’ll document fixes in PRs and reference CVEs if applicable.

## Data handling
- Use only the provided **Kaggle Fitbit dataset**.
- Do **not** commit any personal data, raw device exports, or identifiable information.
- Large data files: prefer Git LFS or link to source; avoid pushing new datasets without team consent.

## Dependencies
- Keep dependencies minimal. Use pinned versions where possible.
- Run GitHub’s **Dependabot alerts** and **Code scanning** (see below).

## Development & PR hygiene
- All changes to `main` must go through PRs.
- Require at least **1 reviewer**.
- Require checks to pass (lint/tests if configured).
- No force-pushes to `main`.

## GenAI usage
- It’s allowed per unit rules, but:
  - **Never** paste secrets or private data into prompts.
  - Review and test all generated code/text before merging.
  - Cite GenAI usage where required by the assignment (README/wiki/notebooks).

