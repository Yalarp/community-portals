---
name: greenhouse-search
version: 1.0.0
description: >
  Use this skill whenever the user wants to search open jobs at any company that hosts its
  careers page on Greenhouse (job-boards.greenhouse.io or boards.greenhouse.io), filter a
  company's Greenhouse postings by keyword, location, department, or recency, or fetch the
  full description of a Greenhouse job URL. Trigger phrases include: greenhouse jobs,
  job-boards.greenhouse.io, boards.greenhouse.io, search greenhouse board, company jobs on
  greenhouse.
context: fork
enabled: false  # Generic ATS portal - opt-in; enable when tracking companies on Greenhouse
allowed-tools: Bash(bun run .agents/skills/greenhouse-search/cli/src/cli.ts *)
---

# Greenhouse Search Skill

Search live job listings on any company's public Greenhouse job board via Greenhouse's
official public Job Board API (`boards-api.greenhouse.io`). No authentication needed,
**zero runtime dependencies** - it runs with just `bun`.

Because Greenhouse is an applicant tracking system (ATS) rather than a single aggregated
board, `search` takes a `--company <board-token>` parameter (the slug in
`https://job-boards.greenhouse.io/<board-token>`).

## Personal use, low volume

This CLI contacts only `https://boards-api.greenhouse.io/v1/boards/...` (allowed by
`boards-api.greenhouse.io/robots.txt`, which only disallows `/embed/`). It refuses every
other host including via redirects, never submits applications, and sends an honest
personal-tool User-Agent. Keep request volume low and use for personal job search.

## When to use this skill

- Search open roles at any company using Greenhouse by passing its board token (`--company`)
- Filter a company's open roles by keyword, location, department, or recency (`--jobage`)
- Fetch the full, cleaned description and metadata of any `job-boards.greenhouse.io` or
  `boards.greenhouse.io` posting URL

## Commands

### Search job listings for a company

```bash
bun run .agents/skills/greenhouse-search/cli/src/cli.ts search --company <board-token> [flags]
```

Key flags:

- `--company <token>` / `-c <token>` (required) - Greenhouse board token from the company's
  careers URL (for example `stripe`, `deepintent`, `airbnb`).
- `--query <text>` / `-q <text>` - Case-insensitive substring matched against title,
  location, and department names.
- `--location <text>` / `-l <text>` - Case-insensitive substring matched against the job's
  location string (for example `"Pune"`, `"Remote"`, `"London"`).
- `--department <text>` / `-d <text>` - Case-insensitive substring matched against department
  names (when returned by the board).
- `--jobage <days>` - Only postings updated within the last N days.
- `--limit <n>` / `-n <n>` - Cap the number of results emitted after filtering.
- `--format json|table|plain` - Output format (default `json`).

### Fetch full job detail

```bash
bun run .agents/skills/greenhouse-search/cli/src/cli.ts detail <url-or-board/id> [--format json|plain]
```

Accepts any of:

- A full Greenhouse job URL (`https://job-boards.greenhouse.io/<board>/jobs/<id>`,
  `https://job-boards.eu.greenhouse.io/<board>/jobs/<id>`, or
  `https://boards.greenhouse.io/<board>/jobs/<id>`)
- `<board>/<id>` (for example `deepintent/6241731004`)
- Numeric `<id>` paired with `--company <board>`

## Usage examples

```bash
# Search Software Engineer roles on a company's Greenhouse board
bun run .agents/skills/greenhouse-search/cli/src/cli.ts search -c deepintent -q "Software" -l Pune --format table

# Filter to roles updated in the last 14 days
bun run .agents/skills/greenhouse-search/cli/src/cli.ts search -c stripe -q "Backend" --jobage 14 --format table

# Fetch full description for a specific Greenhouse posting URL
bun run .agents/skills/greenhouse-search/cli/src/cli.ts detail "https://job-boards.greenhouse.io/deepintent/jobs/6241731004" --format plain
```
