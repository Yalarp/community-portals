# Greenhouse Job Board API Reference

## Public API endpoints used

All network calls target Greenhouse's documented public Job Board API on
`https://boards-api.greenhouse.io` (no authentication required):

- **List postings:** `GET https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs`
  - Returns `{ "jobs": [ ... ] }` with `id`, `title`, `company_name`, `location.name`,
    `absolute_url`, `first_published`, `updated_at`, `requisition_id`, `language`, and
    `application_deadline`.
  - The API returns the company's active job list without server-side keyword filtering;
    `--query`, `--location`, `--department`, `--jobage`, and `--limit` filter client-side.
- **Job detail:** `GET https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs/{id}`
  - Returns the full posting metadata plus `content` (HTML-encoded job description),
    `departments`, and `offices`.

## Supported posting URL formats for `detail`

The `detail` command parses the board token and numeric job ID from:

- `https://job-boards.greenhouse.io/{board_token}/jobs/{id}`
- `https://job-boards.eu.greenhouse.io/{board_token}/jobs/{id}`
- `https://boards.greenhouse.io/{board_token}/jobs/{id}`
- `{board_token}/{id}`
- `{id}` together with `--company {board_token}`

The CLI never fetches the HTML job page directly; it extracts `{board_token}` and `{id}`
and calls `https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs/{id}`.

## robots.txt and host/path guard

- Checked `https://boards-api.greenhouse.io/robots.txt`: only `Disallow: /embed/`. All
  `/v1/boards/...` endpoints are allowed.
- Checked `https://job-boards.greenhouse.io/robots.txt`: no active `Disallow` rules.
- `isAllowedApiUrl()` restricts every outbound HTTP request (including manual redirect
  targets) to `https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs` and
  `https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs/{id}` where
  `board_token` matches `^[a-zA-Z0-9_-]{1,100}$` and `id` matches `^[0-9]{1,20}$`.
