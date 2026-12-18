---
name: mskit-topease-export
description: Export a customer list from Topease CRM filtered by 合作状态 (cooperation status). Defaults to 已建档; when the user names a status, that status is exported instead. Use when the user asks to export customers needing background checks, the daily 背调 list, or leads of any given 合作状态. This skill is the orchestrator — it gates on profile, delegates the browser filtering/export to the mskit-topease-export-worker subagent in an isolated context, then imports the exported spreadsheet into the main session for processing.
---

# Daily Background-Check List Export (orchestrator)

Export the customers that need background checking each day from Topease CRM: leads whose 合作状态 is 「已建档」. This skill **orchestrates only** — it never drives the browser. All browser work (filter panel, select all, export — which produces large screenshots/DOM) is delegated to the **`mskit-topease:mskit-topease-export-worker`** subagent in an isolated context. This skill gates on profile, delegates, and then **imports the exported spreadsheet into this main session** so the list can be processed here.

## Profile Gate (hard gate)

Before any work, verify the user's own company profile via the workbench MCP (App Data `user-profile`, raw). Valid = real company identity and products present; missing/empty/template = not valid. If MCP is unavailable or the profile is invalid, **refuse to work**, ask for company introduction / product catalogue / website materials, and do not touch Topease. This gate overrides the rest of this skill.

## What "needs background check" means (core logic)

The queue is defined by exactly one filter: **合作状态** on the 线索列表 (lead list) in Topease CRM. It defaults to **已建档** (the daily background-check queue); if the user names a different status, use that status instead. The worker sets only this one filter in the expanded filter panel, confirms, selects all matching leads, and exports them. No other filter is applied. This is a read-only export — CRM data is not modified.

## Browser choice (passed to the worker, not driven here)

Derive the browser from the user's request: `edge` (default) or `chrome`. If explicitly named, pass it; otherwise pass `null` (worker defaults to Edge). Do not open or inspect a browser in this context — the worker reuses a signed-in tab, launches with code if needed, and falls back per its rules. It reports which browser it used.

## Hard Rules (orchestrator)

1. **No browser work here.** Never navigate, click, screenshot, or read a Topease page in this context — delegate to the worker.
2. **Read-only.** This skill only exports a list; it never edits CRM records. No confirmation gate is required for a pure export, but state clearly that an export is about to run.
3. **One filter only.** Insist the worker applies only 合作状态=已建档 and clears stale filters — never export an unfiltered or differently-filtered list as the background-check queue.
4. **The export file comes back to THIS session.** The worker reports the downloaded file path; import it here (read the spreadsheet with the sheet tooling / spreadsheet MCP) and present it to the user.
5. **Honest reconciliation.** `no-rows` is a valid outcome (no customers need background checks today) — report it plainly, never fabricate a list. A `failed` outcome is relayed with its screenshot path.

## Input

- Optional: a specific 合作状态 to filter by (defaults to 已建档). Optional: explicit browser (`edge`/`chrome`).
- Optional: `excludeAlreadyExported` (default false) — if the user wants only rows never exported before, pass true so the worker checks 「不包含历史导出过的数据」 in the export dialog.
- No company list is needed — this skill reads who qualifies directly from Topease by the status filter.

## Working directory

`<cwd>/topease-export/` — worker stores screenshots here; the downloaded spreadsheet stays in the browser's default download directory (path reported back). Create the working directory with a shell command if needed.

## Workflow

```
Phase 0  Profile gate (here)
Phase 1  Resolve status + browser, announce the export (here)
Phase 2  Delegate EXPORT to worker → filter 合作状态=已建档 → select all → export → file path
Phase 3  Import exported spreadsheet into THIS session and process (here)
```

### Phase 1 — Resolve parameters

Resolve the status (`已建档` unless the user specified another valid 合作状态) and the browser value (`edge`/`chrome`/null). Tell the user a background-check-list export is starting and which status filter will be applied. Do not touch Topease here.

### Phase 2 — Delegate export

Spawn **`mskit-topease:mskit-topease-export-worker`**:

```json
{
  "browser": null,
  "status": "已建档"
}
```

The worker enters CRM → 线索列表 (the lead LIST, not 线索联系人 — verified live), where the filter panel is expanded by default. It sets the first-row fourth filter 合作状态 to 已建档, clears any other active filters, clicks 确定, verifies the filter, selects all matching leads across pages, clicks 导出, then confirms the export dialog (optionally ticking 「不包含历史导出过的数据」 if requested) and clicks 确定 to produce the file. It returns `{status, outcome, source, rowCount, exportFile, appliedFilters, detail, screenshot}`. Relay which browser it used. If the worker fails entirely (no browser / logged out), stop and tell the user — do not attempt browser work here.

### Phase 3 — Import and process the spreadsheet

- **`outcome: "exported"`** with an `exportFile` path → read the spreadsheet in THIS session using the available sheet tool / spreadsheet MCP (absolute local path, possibly Windows e.g. `C:/Users/<user>/Downloads/<file>.xlsx`). Present the list to the user: total count and a table of the key columns as available (线索标题 / 客户公司 / 合作状态 / 公司网址 / 联系人 etc.). Confirm the exported row count matches the worker's reported `rowCount`; report any mismatch.
- **`outcome: "no-rows"`** → tell the user plainly that no leads currently have 合作状态=已建档, so there is nothing to background-check today. No file to import.
- **`outcome: "failed"`** → relay the failure and screenshot path; do not fabricate a list.

Then reconcile: status filter applied → rows found (rowCount) → rows exported → rows imported here. Numbers must add up; report mismatches rather than smoothing them over.

## Notes

- The worker owns the exact UI path (CRM → 线索列表 → filter panel → 合作状态=已建档 → 确定 → 全选 → 导出 → 确认对话框确定), pagination handling, export handling, and screenshots — keep this orchestrator free of those details.
- If the worker is unavailable, tell the user the plugin's agent must be installed; do not fall back to driving the browser here.
