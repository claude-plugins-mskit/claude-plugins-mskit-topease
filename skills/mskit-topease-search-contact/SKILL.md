---
name: mskit-topease-search-contact
description: Find and retrieve customer contacts from Topease CRM for one or many companies. Use when the user asks for the contacts of a customer, wants to look up/fill/export contacts by company name, or wants a contact list from Topease. This skill is the orchestrator — it first resolves each company's record from the mskit-mcp-trade workbench (country, website), then parses the list, gates the plan on confirmation, delegates browser work (CRM membership check, country selection, contact fill, export) to the mskit-topease-contact-worker subagent in an isolated context, then imports the exported spreadsheet into the main session for processing.
---

# Customer Contact Lookup (orchestrator)

Find customer contacts in Topease CRM for a supplied list of companies. This skill **orchestrates only** — it never drives the browser. All browser work (which produces large screenshots/DOM and would bloat this conversation) is delegated to the **`mskit-topease:mskit-topease-contact-worker`** subagent, which runs in an isolated context and handles one or many companies per call. This skill parses the list, builds a plan, gates it on confirmation, delegates execution, and then **imports the exported spreadsheet into this main session** so the contacts can be processed here.

## Profile Gate (hard gate)

Before any work, verify the user's own company profile via the workbench MCP (App Data `user-profile`, raw). Valid = real company identity and products present; missing/empty/template = not valid. If MCP is unavailable or the profile is invalid, **refuse to work**, ask for company introduction / product catalogue / website materials, and do not touch Topease. This gate overrides the rest of this skill.

## Two kinds of customers (core logic)

Customers fall into two groups, and the flow depends on which one a company is in:

1. **Already in Topease CRM** — go straight to viewing/exporting its contacts. If it has **fewer than 5 contacts**, run 联系人搜索 to top them up before exporting (in `fill` mode).
2. **Not in Topease CRM** — first add it to CRM from 外贸资讯宝 → 找客户: select the target country first (top-left 全部国家 dropdown), search by exact name, then use **only the 采购商 result tab** (供应商/other tabs ignored). **Do not discard similar names outright**: the worker opens each candidate's 公司详情 → 企业概况 and compares its official website with the supplied `website`. An exact name OR a matching official website (normalized: lowercase, strip scheme/`www.`/trailing slash) qualifies as the same company; only then follow the already-in-CRM flow. Add at most one company per record.
3. **Not in Topease at all** (`not-found`) — neither CRM 线索列表 nor 外贸资讯宝/找客户 (selected country + 采购商 tab) has an exact-name match, and no similar name's 企业概况 website matches the target `website`. The worker **hard-stops** on these (no relaxed keywords, no lookalike companies added). **THIS session — not the worker — adds them to the workbench 「无法补全」 folder via MCP.** No contact export is possible for them.

The worker decides membership by searching the company name in 线索列表 — the same search used by the state skill. Do not assume membership either way.

## Customer info comes from the workbench (mskit-mcp-trade) — hard gate

**The country is NOT guessed by the worker and NOT taken from the user's prompt.** This session must resolve every company against the **mskit-mcp-trade** workbench FIRST, and pass the resulting `country` / `website` / `indexCode` to the worker. The worker, upon entering 外贸资讯宝 → 找客户, selects that country **before** typing the name (top-left 全部国家 dropdown → 输入国家名称查找). Its job is browser-only; it has no workbench lookup.

Resolution steps (in THIS session, before Phase 1 delegation):
1. `query-customers` with `query` = the full company name (verbatim). Exclude `noIntent: true` entries. Prefer an exact company-name match; the result gives `indexCode`, `country` (two-letter code like `IN`/`AU`), `city`, `state`.
2. `get-customer-by-id` with that `indexCode` for the full profile: confirm `country` and read `website`.
3. Map the two-letter `country` code to the country name the Topease selector expects (e.g. `AU` → `澳大利亚`, `IN` → `印度`, `PT` → `葡萄牙`) and pass it as `country` in the worker record. Pass `website` too (it may be null — say so if missing). Keep `indexCode` for the later folder filing.
4. If the company cannot be resolved in the workbench (no exact match, or MCP unavailable), **do not let the worker guess a country**: set `country: null`, note it in the plan, and ask the user for the country/website before the 找客户 step. The worker leaves 全部国家 unchanged when `country` is absent.

## Browser choice (passed to the worker, not driven here)

Derive the browser from the user's request: `edge` (default) or `chrome`. If explicitly named, pass it; otherwise pass `null` (worker defaults to Edge). Do not open or inspect a browser in this context — the worker reuses a signed-in tab, launches with code if needed, and falls back per its rules. It reports which browser it used.

## Hard Rules (orchestrator)

1. **No browser work here.** Never navigate, click, screenshot, or read a Topease page in this context — delegate to the worker.
2. **Confirm before writes.** Adding a company to CRM and 填充联系人 modify CRM data. Present the plan and get **explicit confirmation** before the write phase — this includes any fill triggered by a company having fewer than 5 contacts. A pure lookup/export plan (no top-up) can proceed on the user's original request without a second confirmation.
3. **Batch many records per call.** Pass all companies in one worker call (split into ~10-record batches only for very large lists). Never spawn one subagent per company.
3a. **Resolve workbench info first.** Every worker record must carry the `country` (country name, mapped from the workbench two-letter code), `website`, and `indexCode` obtained from mskit-mcp-trade above. Never ask the worker to infer a country; never pass the raw two-letter code as the country name.
4. **The export file comes back to THIS session.** The worker reports the downloaded file path; import it here (read the spreadsheet with the sheet tooling / spreadsheet MCP) and process it for the user.
5. **Honest reconciliation.** Use the worker's returned JSON verbatim; a company without a real export path is never reported as exported.
6. **`not-found` → THIS session adds it to the workbench 「无法补全」 folder.** The worker never touches workbench folders; never relax a company name or add a lookalike company to CRM to avoid a `not-found`. A similar name is acceptable only when its 企业概况 official website matches the target `website`. Resolve the customer's workbench 索引号 (query-customers by company name), then add to folder `无法补全` (folderId 16) via `add-customers-to-folder` — idempotent, safe to retry. Do this in Phase 5; tell the user which companies were filed there.

## Input

- **One or many company names** (list, spreadsheet, or pasted text). For each, THIS session resolves `country` / `website` / `indexCode` from the **mskit-mcp-trade** workbench (see "Customer info comes from the workbench" above) and attaches them to the worker record. `country` (mapped to the country name) drives the 找客户 country selector and MUST be selected before searching; `website` is the decisive check for accepting a similar-named candidate (its 企业概况 官网 must match). If the workbench has no website, similar names cannot be verified → report `not-found`; if it has no country, ask the user rather than letting the worker guess.
- **Intent** per company: `lookup` (default — find & count & export existing contacts, read-only) or `fill` (find, and if contacts are **fewer than 5**, top them up via 联系人搜索 before exporting). The top-up threshold defaults to 5 and is passed to the worker as `minContacts`. If the user just says "find contacts", infer `fill` so sparse companies are not silently skipped — but reflect this in the plan shown for confirmation.

## Working directory

`<cwd>/topease-contacts/` — worker stores screenshots here; downloaded spreadsheets stay in the browser's default download directory (path reported back). Create the working directory with a shell command if needed.

## Workflow

```
Phase 0  Profile gate (here)
Phase 0b Resolve each company in mskit-mcp-trade → country (name) + website + indexCode (here)
Phase 1  Parse & normalize the company list (here)
Phase 2  Delegate LOOKUP to worker → CRM membership + contact status per company
Phase 3  Build plan → show → confirm if writes are needed (here)
Phase 4  Delegate EXECUTE to worker → add-to-CRM / fill / export → file paths
Phase 5  Import spreadsheets + file `not-found` companies into 「无法补全」 (here)
```

### Phase 1 — Parse the list

Normalize/dedup company names, attach the workbench-resolved `country` / `website` / `indexCode` from Phase 0b, present the count and first rows. Keep each company name as a **full verbatim string — never tokenize/split into words** (the worker types it whole into every search box). Resolve browser value (`edge`/`chrome`/null) and intent (`lookup`/`fill`). Do not touch Topease yet.

### Phase 0b — Resolve workbench info (in THIS session, via mskit-mcp-trade)
Run the resolution steps in "Customer info comes from the workbench" above for every company BEFORE Phase 1. Output per company: `{company, country: <country name>, website, indexCode}`. If country is missing/unresolvable, stop that company and ask the user — the worker must never enter 找客户 without a country from the workbench.

### Phase 2 — Delegate lookup (read-only)

Spawn **`mskit-topease:mskit-topease-contact-worker`** with `task: lookup`:

```json
{
  "browser": null,
  "minContacts": 5,
  "records": [
    {"company": "AME SYSTEM VIC PTY LTD", "website": "https://www.amesystem.com.au/", "country": "澳大利亚", "task": "lookup"}
  ]
}
```

The worker searches each company in 线索列表, reports whether it is already in CRM (`inCrm`), the contact count, and `needsTopUp` (true when count < 5 / `minContacts`). It can export contacts that already exist. This phase is **read-only** — it does NOT add companies or fill contacts. Use its output to classify each company into: already-in-CRM-enough (>=5) / already-in-CRM-sparse (<5, needs top-up) / already-in-CRM-empty (0) / not-in-CRM / undecided.

### Phase 3 — Plan and confirm

Show a per-company plan derived from Phase 2:

- already-in-CRM + contacts >= 5 → export only (no write)
- already-in-CRM + contacts < 5 (incl. 0) → 联系人搜索 → 填充联系人 → 填充并退出 → export (write: filling to top up to 5+)
- not-in-CRM → 外贸资讯宝 → 找客户 (select country first, then 采购商 tab only) → exact-name match, or a similar name whose 企业概况 官网 matches the target website → 加入CRM → then the above (write: adding + maybe filling). Report which candidate was accepted and how it was matched.
- not-found → no contact work possible; will be filed into the workbench 「无法补全」 folder in Phase 5 (write: workbench folder only, no browser)
- undecided → skip and report

If any company needs a write (add-to-CRM or fill), wait for **explicit** confirmation before Phase 4. If the plan is export-only, proceed on the user's request. Do not proceed on silence when writes are involved.

### Phase 4 — Delegate execute (after confirmation if needed)

Spawn the same worker again with the resolved tasks:

```json
{
  "browser": null,
  "minContacts": 5,
  "records": [
    {"company": "ACME LTD", "task": "fill"}
  ]
}
```

Pass only the companies and actions from the confirmed plan. For very large lists, split into batches of ~10 and run sequentially, reporting progress. The worker returns per-company `{company, inCrm, outcome, source, contactCount, needsTopUp, exportFile, detail, screenshot}`. A company that came back from Phase 2 with `needsTopUp: true` must be sent with `task: fill` here. Relay which browser it used. If the worker fails entirely (no browser / logged out), stop and tell the user — do not attempt browser work here.

### Phase 5 — Import and process the spreadsheet

For each worker result with an `exportFile` path:

1. Read the spreadsheet in THIS session using the available sheet tool / spreadsheet MCP (path is an absolute local file path, possibly on Windows e.g. `C:/Users/<user>/Downloads/<file>.xlsx`).
2. Present the contacts to the user: company, contact count, and a table of name / title / email / phone / social / location as available. For topped-up companies, state the before → after contact count so the fill is transparent.
3. Combine across companies into one consolidated view when the user asked for a combined list; deduplicate by email where sensible and say so.
4. Honestly list companies with `no-contacts`, `not-found`, `undecided`, or `failed` (include screenshot paths) — never fill gaps with invented data.
5. **After processing each spreadsheet, file that company into 「补全客户」** (see below). This is the follow-up the worker flags with `fileToFolder: "补全客户"`. Do it here in THIS session, via MCP — never in the worker.

### Filing exported companies into 「补全客户」 (in THIS session, via MCP)

For each worker result that has a real `exportFile` (and `fileToFolder: "补全客户"`), **after** its spreadsheet has been imported and processed above:

1. Resolve the customer's workbench 索引号: `query-customers` with the company name. Prefer an exact company-name match; if none / multiple, report and do not file rather than guessing.
2. Add to the folder: `add-customers-to-folder` with `folderId: 14` (name 「补全客户」) and the 索引号. Alternatively pass `folderName: "补全客户"` for exact-name targeting. This tool is idempotent (existing links skipped, noIntent customers skipped) — already filed is not a failure.
3. Tell the user which companies were filed into 「补全客户」 and which could not be resolved. Do not attempt this inside the worker — it has no workbench-folder access; it only emits `fileToFolder`.

### Filing `not-found` companies into 「无法补全」 (in THIS session, via MCP)

For each worker result with `outcome: "not-found"`:

1. Resolve the customer's workbench 索引号: `query-customers` with the company name. Prefer an exact company-name match; if none / multiple, report and do not file rather than guessing.
2. Add to the folder: `add-customers-to-folder` with `folderId: 16` (name 「无法补全」) and the 索引号(s). This tool is idempotent (existing links are skipped, noIntent customers skipped) — a company already in the folder is not a failure.
3. Tell the user which companies were filed into 「无法补全」 and which could not be resolved. This is the terminal action for `not-found` — there is no contact export for them.
4. Do not attempt any of this inside the worker; it has no workbench-folder access.

Then reconcile: input companies N → in CRM K → exported E → filled F → added A → filed-not-found X → failed/undecided U. Numbers must add up; report mismatches rather than smoothing them over.

## Notes

- The worker owns the exact UI paths (线索列表 search → 更多/查看 → 联系人信息, 联系人搜索/填充联系人/填充并退出, 外贸资讯宝/找客户 → select country → 采购商 tab → click a similar-named candidate → 企业概况 → compare 官网 → 加入CRM), the top-up threshold check (fewer than 5 contacts → fill), the export handling, and screenshots — keep this orchestrator free of those details.
- If the worker is unavailable, tell the user the plugin's agent must be installed; do not fall back to driving the browser here.
