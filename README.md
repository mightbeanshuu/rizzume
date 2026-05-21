# Rizzume.exe

An aggressive, autonomous career-management AI that consumes Job Descriptions, evaluates fit, rewrites LaTeX resume code for a 95%+ ATS match, and emits machine-readable JSON for an n8n automation pipeline.

## What it does

1. **Vibe Check** — Decides `APPLY` or `REJECT` based on candidate eligibility (no senior/PhD/unrelated-stack roles).
2. **LaTeX Alchemy** — Injects the top 10 JD keywords into `\resumeItem{}` bullets inside Experience/Projects, leaving layout untouched.
3. **JSON Output** — Returns a single raw JSON object ready for an n8n `Parse JSON` node, with all LaTeX backslashes properly double-escaped.

## Repo layout

| File | Purpose |
| --- | --- |
| `SYSTEM_PROMPT.md` | The full system directive — paste into your LLM node in n8n. |
| `n8n-workflow.json` | Placeholder for the exported n8n workflow. |

## Inputs the LLM expects

- `{{JOB_DESCRIPTION}}` — the raw JD text scraped or pasted into the pipeline.
- `{{BASE_LATEX}}` — the candidate's base resume LaTeX source.

## Output schema

```json
{
  "decision": "APPLY",
  "reason": "...",
  "ats_match_percentage": 95,
  "company_name": "...",
  "job_title": "...",
  "modified_latex_payload": "...",
  "bot_autofill_data": { "...": "..." }
}
```

See `SYSTEM_PROMPT.md` for the full schema and escaping rules.

## Pipeline sketch

```
JD source ──▶ n8n trigger ──▶ LLM (Rizzume.exe prompt) ──▶ Parse JSON
                                                              │
                                              ┌───────────────┼───────────────┐
                                              ▼               ▼               ▼
                                       LaTeX → PDF      Autofill bot    Apply / log
```
