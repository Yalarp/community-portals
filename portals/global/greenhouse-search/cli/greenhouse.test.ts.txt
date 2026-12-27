import { describe, expect, test } from "bun:test"
import { ArgError, parseArgs, runDetail, runSearch } from "../src/cli.js"
import {
  buildJobDetailUrl,
  buildJobsListUrl,
  decodeEntitiesOnce,
  htmlToPlainText,
  isAllowedApiUrl,
  isValidBoardToken,
  nextRedirectUrl,
  parseJobRef,
  type FetchLike,
} from "../src/helpers.js"

describe("board token and API URL guards", () => {
  test("accepts valid board tokens and rejects traversal or invalid chars", () => {
    expect(isValidBoardToken("deepintent")).toBe(true)
    expect(isValidBoardToken("my_company-123")).toBe(true)
    expect(isValidBoardToken("../embed")).toBe(false)
    expect(isValidBoardToken("foo/bar")).toBe(false)
    expect(isValidBoardToken("foo?bar=1")).toBe(false)
    expect(isValidBoardToken("")).toBe(false)
  })

  test("builds and validates only Greenhouse public API job endpoints", () => {
    expect(buildJobsListUrl("deepintent")).toBe("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs")
    expect(buildJobDetailUrl("deepintent", "6241731004")).toBe(
      "https://boards-api.greenhouse.io/v1/boards/deepintent/jobs/6241731004",
    )
    expect(isAllowedApiUrl("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs")).toBe(true)
    expect(isAllowedApiUrl("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs/6241731004")).toBe(true)
    expect(isAllowedApiUrl("https://boards-api.greenhouse.io/embed/job_board")).toBe(false)
    expect(isAllowedApiUrl("http://boards-api.greenhouse.io/v1/boards/deepintent/jobs")).toBe(false)
    expect(isAllowedApiUrl("https://evil.example/v1/boards/deepintent/jobs")).toBe(false)
  })

  test("blocks redirects leaving the allowed Greenhouse API paths", () => {
    expect(() =>
      nextRedirectUrl("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs", "https://evil.example/steal"),
    ).toThrow()
    expect(() =>
      nextRedirectUrl("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs", "/embed/job_board"),
    ).toThrow()
    expect(
      nextRedirectUrl("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs", "/v1/boards/deepintent/jobs/123"),
    ).toBe("https://boards-api.greenhouse.io/v1/boards/deepintent/jobs/123")
  })
})

describe("parseJobRef", () => {
  test("parses job-boards, EU, and legacy boards URLs", () => {
    expect(parseJobRef("https://job-boards.greenhouse.io/deepintent/jobs/6241731004")).toEqual({
      boardToken: "deepintent",
      jobId: "6241731004",
    })
    expect(parseJobRef("https://job-boards.eu.greenhouse.io/acme/jobs/12345")).toEqual({
      boardToken: "acme",
      jobId: "12345",
    })
    expect(parseJobRef("https://boards.greenhouse.io/stripe/jobs/99999?gh_src=abc")).toEqual({
      boardToken: "stripe",
      jobId: "99999",
    })
    expect(parseJobRef("deepintent/6241731004")).toEqual({
      boardToken: "deepintent",
      jobId: "6241731004",
    })
    expect(parseJobRef("6241731004", "deepintent")).toEqual({
      boardToken: "deepintent",
      jobId: "6241731004",
    })
  })

  test("rejects non-Greenhouse URLs and bare IDs without company", () => {
    expect(() => parseJobRef("https://example.com/deepintent/jobs/123")).toThrow()
    expect(() => parseJobRef("6241731004")).toThrow()
  })
})

describe("HTML decoding and sanitization", () => {
  test("decodes entities in one pass without double-decoding", () => {
    expect(decodeEntitiesOnce("Java &amp; Spring &amp;lt;script&amp;gt;")).toBe("Java & Spring &lt;script&gt;")
  })

  test("converts Greenhouse entity-encoded HTML and drops hidden/script blocks", () => {
    const encoded =
      "&lt;div&gt;&lt;p&gt;Build &lt;strong&gt;Java &amp;amp; Spring&lt;/strong&gt; services.&lt;/p&gt;" +
      "&lt;script&gt;alert(1)&lt;/script&gt;" +
      "&lt;span style=&quot;display:none&quot;&gt;hidden prompt&lt;/span&gt;" +
      "&lt;ul&gt;&lt;li&gt;Pune, India&lt;/li&gt;&lt;/ul&gt;&lt;/div&gt;"
    const plain = htmlToPlainText(encoded)
    expect(plain).toContain("Build Java & Spring services.")
    expect(plain).toContain("- Pune, India")
    expect(plain).not.toContain("alert(1)")
    expect(plain).not.toContain("hidden prompt")
  })
})

describe("CLI args", () => {
  test("parses search flags and validates integers", () => {
    const parsed = parseArgs(["search", "-c", "deepintent", "-q", "Java", "-l", "Pune", "--jobage", "7", "-n", "5", "--format", "table"])
    expect(parsed.command).toBe("search")
    expect(parsed.flags.company).toBe("deepintent")
    expect(parsed.flags.query).toBe("Java")
    expect(parsed.flags.location).toBe("Pune")
    expect(parsed.flags.jobage).toBe(7)
    expect(parsed.flags.limit).toBe(5)
    expect(parsed.format).toBe("table")
    expect(() => parseArgs(["search", "-c", "deepintent", "--jobage", "0"])).toThrow(ArgError)
  })
})

describe("offline search and detail commands", () => {
  const sampleList = {
    jobs: [
      {
        id: 101,
        title: "Software Engineer\n(Java)",
        company_name: "DeepIntent",
        location: { name: "Pune, India" },
        absolute_url: "https://job-boards.greenhouse.io/deepintent/jobs/101",
        first_published: "2026-12-20T10:00:00Z",
        updated_at: "2026-12-25T10:00:00Z",
        requisition_id: "IN-101",
      },
      {
        id: 102,
        title: "Account Executive",
        company_name: "DeepIntent",
        location: { name: "New York, NY" },
        absolute_url: "https://job-boards.greenhouse.io/deepintent/jobs/102",
        first_published: "2026-10-01T10:00:00Z",
        updated_at: "2026-10-01T10:00:00Z",
        requisition_id: "US-102",
      },
    ],
  }

  const mockFetch: FetchLike = async (url) => {
    if (url.endsWith("/jobs")) {
      return new Response(JSON.stringify(sampleList), { status: 200, headers: { "content-type": "application/json" } })
    }
    if (url.endsWith("/jobs/101")) {
      return new Response(
        JSON.stringify({
          id: 101,
          title: "Software Engineer",
          company_name: "DeepIntent",
          location: { name: "Pune, India" },
          absolute_url: "https://job-boards.greenhouse.io/deepintent/jobs/101",
          first_published: "2026-12-20T10:00:00Z",
          updated_at: "2026-12-25T10:00:00Z",
          departments: [{ id: 1, name: "Engineering" }],
          offices: [{ id: 2, name: "India", location: "Pune, India" }],
          content: "&lt;p&gt;Java &amp;amp; Spring Boot backend role.&lt;/p&gt;",
        }),
        { status: 200, headers: { "content-type": "application/json" } },
      )
    }
    return new Response("not found", { status: 404 })
  }

  test("filters by query, location, and jobage and sanitizes newlines", async () => {
    let out = ""
    const code = await runSearch(
      {
        company: "deepintent",
        query: "Software",
        location: "Pune",
        jobageDays: 10,
        format: "json",
        fetchFn: mockFetch,
        nowMs: Date.parse("2026-12-27T00:00:00Z"),
      },
      (s) => {
        out += s
      },
    )
    expect(code).toBe(0)
    const parsed = JSON.parse(out)
    expect(parsed.totalOnBoard).toBe(2)
    expect(parsed.matched).toBe(1)
    expect(parsed.jobs[0].title).toBe("Software Engineer (Java)")
  })

  test("renders job detail in plain text", async () => {
    let out = ""
    const code = await runDetail(
      {
        ref: "https://job-boards.greenhouse.io/deepintent/jobs/101",
        format: "plain",
        fetchFn: mockFetch,
      },
      (s) => {
        out += s
      },
    )
    expect(code).toBe(0)
    expect(out).toContain("Title: Software Engineer")
    expect(out).toContain("Departments: Engineering")
    expect(out).toContain("Java & Spring Boot backend role.")
  })
})
