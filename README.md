# RNR Lead Auto-Shuffle System

A Google Apps Script that automatically keeps RNR (Ring No Response) lead piles under control across a sales/counselling team in **Bitrix24** — capping how many RNR leads each counsellor holds and funneling the overflow into a shared "bucket" account. Designed to survive Google Apps Script's execution limits without ever leaving a stuck or corrupted run behind.

---

## 📌 Background

RNR leads accumulate over time as counsellors work through their pipeline, and without a house-keeping process, some counsellors end up sitting on hundreds of stale RNR leads while others could be working them. This script automates the redistribution: each counsellor keeps their most recent N RNR leads, and everything older gets reassigned to a shared bucket for follow-up.

Because a full team sweep can involve thousands of API calls — well beyond what a single Google Apps Script execution (~6 min) can handle — this was built as a **self-resuming background job**, not a one-shot script.

## 🚀 What This Achieved

- **Automated a manual redistribution chore** — no more manually checking each counsellor's RNR count and reassigning leads by hand.
- **Crash-proof, chunk-safe execution** — long sweeps automatically break into multiple batches, each picking up exactly where the last one left off, even across Apps Script's time limits.
- **Self-healing locks** — a heartbeat mechanism detects and clears stale/crashed sweep state automatically, so one failed run never permanently blocks future sweeps.
- **Zero double-processing** — `LockService` ensures overlapping triggers (e.g., a delayed trigger firing alongside a manual retry) never process the same batch twice.
- **Full visibility without micromanagement** — admins get progress emails during long sweeps and a detailed per-counsellor summary email when the sweep finishes, with no need to babysit the sheet or Bitrix24 directly.
- **Safe dry-run diagnostics** — a "Run Diagnosis" mode reports exactly how many leads would move before anything actually changes, reducing surprises.

## ⚙️ How It Works

1. **Reads team structure** from a `Team Members` sheet (`Name`, `Bitrix24 User ID`, `Role`). Exactly one row must be marked `Role = bucket` — the shared account that receives overflow leads.
2. **Reads the keep threshold** from a `Config` sheet (defaults to 50 if not set).
3. **On "Run Manual Sweep":**
   - Checks for an already-active sweep (via heartbeat) to prevent double-starts.
   - Auto-clears any stale/crashed lock (no heartbeat for 10+ minutes).
   - Initializes progress state in Script Properties and schedules the first background batch.
4. **Each background batch (`continueSweep`):**
   - Acquires a script lock so no two batches run simultaneously.
   - Resumes from the saved cursor (which team member, which leads still queued).
   - Fetches all RNR leads for the current counsellor, sorts oldest-first, and keeps the most recent N (per the configured threshold).
   - Reassigns the older excess leads to the bucket user via `crm.lead.update`.
   - If it hits its ~4-minute time budget mid-work, it saves exact progress, emails a status update, and schedules the next batch in 30 seconds.
5. **On completion:** clears all state and emails a full HTML summary — total leads moved, total kept, and a per-counsellor breakdown.
6. **On fatal error:** wipes all sweep state and emails admins the error — never leaves a dead lock hanging around.

## 🖱️ Usage

Opens a custom menu in Google Sheets: **🔄 RNR Shuffle**

| Menu Item | Description |
|---|---|
| ▶ Run Manual Sweep | Starts the batched redistribution process |
| 🔍 Run Diagnosis | Dry-run — reports lead counts and projected moves without changing anything |
| 🔁 Reset Stuck Sweep | Manually clears sweep state if something gets stuck |

## 🧩 Configuration

- **`WEBHOOK`** — your Bitrix24 REST webhook URL (replace with your own token; don't commit real tokens to a public repo).
- **`RNR_STATUS`** — the Bitrix24 lead status ID representing "RNR" (default `"4"`).
- **`MAX_MS`** — per-batch work budget in ms (default 240000 / 4 min), kept under Apps Script's ~6 min execution kill.
- **`LOCK_TTL_MS`** — how long a sweep can go without a heartbeat before being considered dead (default 10 min).
- **`ADMIN_EMAILS`** — recipients for the final summary and error emails.
- **`BATCH_EMAIL`** — recipients for in-progress batch status emails.
- **`Config` sheet** — set a "keep" value to control how many RNR leads each counsellor retains.
- **`Team Members` sheet** — must include `Name`, `Bitrix24 User ID`, `Role`; exactly one row needs `Role = bucket`.

> ⚠️ **Note:** Update the `WEBHOOK` URL with your own Bitrix24 REST endpoint before running this in your own environment. Store real tokens in Script Properties or another secrets mechanism — never hardcode them in a committed file.

## 🛡️ Safety Design

- **LockService** prevents overlapping batch executions.
- **Heartbeat-based stale detection** auto-clears crashed sweeps instead of requiring manual intervention.
- **Rollback on failure to schedule** — if the next batch can't be scheduled, all state is cleared rather than leaving an orphaned lock.
- **Time-bounded fetches** — `fetchAllForUser` respects a deadline mid-pagination, so a slow API response can't silently exceed Apps Script's execution limit.
- **Partial-queue resumption** — if the sweep pauses mid-way through moving one counsellor's leads, it resumes exactly where it left off rather than restarting that counsellor from scratch.

## 📊 Emails Sent

- **Batch progress email** — sent whenever a sweep pauses mid-run due to the time budget, showing % complete and confirming it will auto-resume.
- **Final sweep summary email** — HTML report with total leads moved, total kept, and a per-counsellor table (Total RNR / Kept / Moved).
- **Error email** — sent to admins if the sweep fails fatally, including the error message and stack trace.

## 📝 Requirements

- A Google Sheet with `Team Members` and `Config` tabs.
- A Bitrix24 REST webhook with permissions for `crm.lead.list` and `crm.lead.update`.
- Google Apps Script permissions for `UrlFetchApp`, `MailApp`, `LockService`, `PropertiesService`, and trigger creation (`ScriptApp`).

---

*Built to keep RNR lead loads balanced across the team automatically — safely, in the background, without manual babysitting.*
