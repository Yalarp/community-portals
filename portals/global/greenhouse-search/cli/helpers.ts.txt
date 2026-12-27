// Data source: Greenhouse's public Job Board API (https://boards-api.greenhouse.io/v1/boards).
// No authentication required. robots.txt only disallows /embed/; /v1/boards/ is allowed.

export const API_ORIGIN = "https://boards-api.greenhouse.io"
const BOARD_TOKEN_RE = /^[a-zA-Z0-9_-]{1,100}$/
const JOB_ID_RE = /^[0-9]{1,20}$/
const API_PATH_RE = /^\/v1\/boards\/[a-zA-Z0-9_-]{1,100}\/jobs(?:\/[0-9]{1,20})?$/
const MAX_REDIRECTS = 5
const UA = "greenhouse-search/1.0 (personal job-search tool, low volume)"

const PUBLIC_BOARD_HOSTS = new Set([
  "job-boards.greenhouse.io",
  "job-boards.eu.greenhouse.io",
  "boards.greenhouse.io",
  "boards.eu.greenhouse.io",
])

export function writeError(error: string, code: string): void {
  process.stderr.write(JSON.stringify({ error: stripControl(error), code: stripControl(code) }) + "\n")
}

export function isValidBoardToken(token: string): boolean {
  return BOARD_TOKEN_RE.test(token)
}

export function isValidJobId(id: string): boolean {
  return JOB_ID_RE.test(id)
}

export function buildJobsListUrl(boardToken: string): string {
  if (!isValidBoardToken(boardToken)) {
    throw new Error(`Invalid Greenhouse board token: "${stripControl(boardToken)}"`)
  }
  return `${API_ORIGIN}/v1/boards/${boardToken}/jobs`
}

export function buildJobDetailUrl(boardToken: string, jobId: string): string {
  if (!isValidBoardToken(boardToken)) {
    throw new Error(`Invalid Greenhouse board token: "${stripControl(boardToken)}"`)
  }
  if (!isValidJobId(jobId)) {
    throw new Error(`Invalid Greenhouse job ID: "${stripControl(jobId)}"`)
  }
  return `${API_ORIGIN}/v1/boards/${boardToken}/jobs/${jobId}`
}

/** True only for https://boards-api.greenhouse.io/v1/boards/<token>/jobs[/{id}]. */
export function isAllowedApiUrl(input: string): boolean {
  try {
    const u = new URL(input)
    if (u.protocol !== "https:" || u.hostname !== "boards-api.greenhouse.io" || u.port !== "") {
      return false
    }
    if (u.username || u.password) return false
    return API_PATH_RE.test(u.pathname)
  } catch {
    return false
  }
}

export function nextRedirectUrl(current: string, location: string | null): string {
  if (!location) throw new Error("Redirect without a Location header")
  const next = new URL(location, current).href
  if (!isAllowedApiUrl(next)) {
    throw new Error("Refusing redirect outside Greenhouse public Job Board API")
  }
  return next
}

export interface JobRef {
  boardToken: string
  jobId: string
}

/** Parse a Greenhouse job URL, "<board>/<id>", or numeric "<id>" (with fallbackCompany). */
export function parseJobRef(input: string, fallbackCompany?: string): JobRef {
  const trimmed = input.trim()
  if (!trimmed) {
    throw new Error("Job URL or ID cannot be empty")
  }

  if (JOB_ID_RE.test(trimmed)) {
    if (!fallbackCompany) {
      throw new Error("Numeric job ID requires --company <board-token> (or pass the full Greenhouse job URL)")
    }
    if (!isValidBoardToken(fallbackCompany)) {
      throw new Error(`Invalid Greenhouse board token: "${stripControl(fallbackCompany)}"`)
    }
    return { boardToken: fallbackCompany, jobId: trimmed }
  }

  const slashMatch = /^([a-zA-Z0-9_-]{1,100})\/([0-9]{1,20})$/.exec(trimmed)
  if (slashMatch) {
    return { boardToken: slashMatch[1], jobId: slashMatch[2] }
  }

  let u: URL
  try {
    u = new URL(trimmed)
  } catch {
    throw new Error("Expected a Greenhouse job URL (https://job-boards.greenhouse.io/<board>/jobs/<id>), <board>/<id>, or numeric ID with --company")
  }

  if (u.protocol !== "https:" || !PUBLIC_BOARD_HOSTS.has(u.hostname)) {
    throw new Error("URL must be an https Greenhouse job board link (job-boards.greenhouse.io or boards.greenhouse.io)")
  }

  const pathMatch = /^\/([a-zA-Z0-9_-]{1,100})\/jobs\/([0-9]{1,20})(?:\/)?$/.exec(u.pathname)
  if (!pathMatch) {
    throw new Error("Could not extract <board>/jobs/<id> from Greenhouse URL")
  }
  return { boardToken: pathMatch[1], jobId: pathMatch[2] }
}

/** Strip terminal control characters (ESC, C0, C1, DEL) and zero-width/bidi formatting characters. */
export function stripControl(text: string, keepNewlines = false): string {
  const noInvisible = text.replace(/[\u200b-\u200f\u202a-\u202e\u2060-\u206f\ufeff]/g, "")
  return keepNewlines
    ? noInvisible.replace(/[\u0000-\u0008\u000b-\u001f\u007f-\u009f]/g, "")
    : noInvisible.replace(/[\u0000-\u001f\u007f-\u009f]/g, " ")
}

export function oneLine(text: string): string {
  return stripControl(text, false).replace(/\s+/g, " ").trim()
}

export function cleanDeep<T>(value: T, keepNewlines = false): T {
  if (typeof value === "string") return stripControl(value, keepNewlines) as T
  if (Array.isArray(value)) return value.map((v) => cleanDeep(v, keepNewlines)) as T
  if (value && typeof value === "object") {
    return Object.fromEntries(
      Object.entries(value).map(([k, v]) => [stripControl(k), cleanDeep(v, keepNewlines)]),
    ) as T
  }
  return value
}

const NAMED_ENTITIES: Record<string, string> = {
  amp: "&",
  lt: "<",
  gt: ">",
  quot: '"',
  apos: "'",
  nbsp: " ",
  ndash: "-",
  mdash: "-",
  lsquo: "'",
  rsquo: "'",
  ldquo: '"',
  rdquo: '"',
  bull: "*",
}

/** Decode HTML entities in a single pass so double-escaped sequences stay literal. */
export function decodeEntitiesOnce(text: string): string {
  return text.replace(/&(?:#x([0-9a-fA-F]{1,6})|#([0-9]{1,7})|([a-zA-Z]{2,12}));/g, (m, hex, dec, name) => {
    if (hex) {
      const cp = Number.parseInt(hex, 16)
      return Number.isFinite(cp) && cp > 0 && cp <= 0x10ffff ? String.fromCodePoint(cp) : m
    }
    if (dec) {
      const cp = Number.parseInt(dec, 10)
      return Number.isFinite(cp) && cp > 0 && cp <= 0x10ffff ? String.fromCodePoint(cp) : m
    }
    const lower = String(name).toLowerCase()
    return Object.prototype.hasOwnProperty.call(NAMED_ENTITIES, lower) ? NAMED_ENTITIES[lower] : m
  })
}

/**
 * Convert Greenhouse's HTML-encoded `content` field into readable plain text.
 * Greenhouse encodes its HTML payload once (e.g. `&lt;p&gt;...&lt;/p&gt;`).
 */
export function htmlToPlainText(raw: string): string {
  if (!raw) return ""
  // Decode Greenhouse's outer JSON-embedded HTML encoding only when tags are entity-encoded.
  let html = /&(lt|#60|#x3c);/i.test(raw) && !/<[a-z!/]/i.test(raw) ? decodeEntitiesOnce(raw) : raw

  // Drop non-visible blocks before converting structure.
  html = html
    .replace(/<script\b[^>]*>[\s\S]*?<\/script>/gi, "")
    .replace(/<style\b[^>]*>[\s\S]*?<\/style>/gi, "")
    .replace(/<noscript\b[^>]*>[\s\S]*?<\/noscript>/gi, "")
    .replace(/<!--([\s\S]*?)-->/g, "")
    .replace(/<([a-z0-9]+)\b[^>]*(?:\bhidden\b|aria-hidden\s*=\s*["']?true["']?|display\s*:\s*none|visibility\s*:\s*hidden)[^>]*>[\s\S]*?<\/\1>/gi, "")

  // Preserve paragraph, heading, and list line breaks.
  html = html
    .replace(/<br\s*\/?>/gi, "\n")
    .replace(/<li\b[^>]*>/gi, "\n- ")
    .replace(/<\/(?:p|div|section|article|h[1-6]|li|ul|ol|tr|blockquote)>/gi, "\n")
    .replace(/<[^>]+>/g, "")

  const decoded = decodeEntitiesOnce(html)
  return stripControl(decoded, true)
    .replace(/[ \t]+\n/g, "\n")
    .replace(/\n{3,}/g, "\n\n")
    .trim()
}

export type FetchLike = (input: string, init?: RequestInit) => Promise<Response>

export async function fetchApiJson<T>(
  startUrl: string,
  opts: { fetchFn?: FetchLike; baseDelayMs?: number } = {},
): Promise<T> {
  const doFetch: FetchLike = opts.fetchFn ?? ((u, init) => fetch(u, init))
  let url = startUrl
  if (!isAllowedApiUrl(url)) {
    throw new Error("Refusing to request a URL outside Greenhouse public Job Board API")
  }
  const maxRetries = 4
  const base = opts.baseDelayMs ?? 400
  let delay = base
  let retries = 0
  let redirects = 0

  for (;;) {
    const response = await doFetch(url, {
      headers: { "User-Agent": UA, Accept: "application/json" },
      redirect: "manual",
      signal: AbortSignal.timeout(15000),
    })

    if (response.status >= 300 && response.status < 400 && response.status !== 304) {
      if (++redirects > MAX_REDIRECTS) throw new Error("Too many redirects")
      url = nextRedirectUrl(url, response.headers.get("location"))
      continue
    }

    if (response.status === 429 || response.status >= 500) {
      if (retries++ >= maxRetries) {
        throw new Error(`Greenhouse API failed: ${response.status} ${response.statusText}`)
      }
      const jitter = Math.floor(Math.random() * base)
      await new Promise((r) => setTimeout(r, delay + jitter))
      delay = Math.min(delay * 2, base * 16)
      continue
    }

    if (response.status === 404) {
      throw new Error("Not found (404): verify the Greenhouse board token and job ID")
    }
    if (!response.ok) {
      throw new Error(`Greenhouse API error: ${response.status} ${response.statusText}`)
    }

    return (await response.json()) as T
  }
}
