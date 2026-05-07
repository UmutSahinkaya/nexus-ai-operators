---
name: nexus-gunaydin
description: Morning briefing handler — Gmail scan, sprint surface, dual-section priorities (Manual/AI), LinkedIn draft check. Designed for solo AI operators running multiple products.
---

# NEXUS Handler: gunaydin (Morning Briefing)

**What it does:** Generates a structured morning briefing for solo operators: Gmail digest, today's priorities split into Manual (you do) vs AI (Claude does) sections, customer health alerts, and learning pulse check.

**When to run:** Once per day at session start. Built-in protection prevents duplicate runs.

---

## Step 0 — Duplicate Run Protection (CRITICAL)

Read `wiki/log.md`. If there's already an entry `## [today's date YYYY-MM-DD] gunaydin` → STOP.

Notify the user:
```
🛑 Günaydın already ran today ([date]).
To avoid state corruption, not re-running.
If you intentionally want to re-run: type "/nexus gunaydin --force"
```

If `--force` flag IS present: add `(force re-run)` note to log and continue.

**Why:** Running twice in one day shifts the date counter by +1 day for all subsequent state files.

---

## Step 0a — Sprint Surface (show at top if active sprint exists)

- Read your active sprint file (e.g., `wiki/state/sprint-[date].md`)
- Find the "Tomorrow's single goal" line
- Show at the **very top** of output (before greeting):
  ```
  🎯 Today: [tomorrow's single goal content]
  Sprint: Day [N] / 10 — [daily goal]
  ```
- If no sprint file: skip silently

---

## Step 0b — Gmail Scan (required daily)

**Preferred (Gmail MCP if available):** Call `mcp__gmail__gmail_daily_digest` tool.

**Fallback:** Run your Gmail scan script. If it fails, add "Gmail scan failed" warning and continue.

**Lead detection rules:**
- Calendly booking notification → 🔴 **Real Lead** (hot)
- Contact form submission with inquiry keywords → 🔴 **Real Lead**
- Count unread messages; surface only important ones

**On real lead detection:**
- Add row to `wiki/state/marketing-pipeline.md` Active Pipeline table
- Add `🔔 New lead: [name/company]` block to morning output

**No lead:** write `unread=N` briefly, continue silently.

---

## Read

1. `wiki/state/pending.md` — count unchecked `- [ ]` lines (pending clips/items)
2. `wiki/state/special-dates.md` — check for events within 7 days:
   ```
   🎉 Special Day: [NAME] — [DATE] (N days / TODAY)
   → Prepare draft: /nexus pazarlama linkedin [day name]
   ```
3. `wiki/log.md` — last 10 entries + last lint date
4. `wiki/overview.md` — "Active Projects" and "Open Questions" sections
5. `wiki/state/marketing-pipeline.md` — flag rows with `last_touch` 5+ days ago
6. `wiki/state/customer-health.md` — active customers table:
   - If `today - last_contact >= cadence_days` → 🟡 yellow
   - If `today - last_contact >= cadence_days + 3` → 🔴 red
   - If all 🟢 → skip silently
7. `wiki/state/roadmap.md` — "This Sprint" table: `active`/`queued` items
8. `wiki/daily/[today-YYYY-MM-DD].md` — if exists, pull pre-planned tasks
9. `wiki/state/habits.md` — LinkedIn schedule + this week's counters
10. `wiki/state/linkedin-drafts/[today-YYYY-MM-DD].md` — if aksam prepared a draft
11. `wiki/daily/[yesterday-YYYY-MM-DD].md` — check for "Evening Close" section:
    - **Missing:** add 🛑 "Yesterday's evening close was skipped" warning
    - **Present:** continue silently
12. `wiki/learning/daily-pulse/[today-YYYY-MM-DD].md` — learning pulse check:
    - **File exists:** read + include as `🧠 Learning Pulse` block
    - **File missing:** add `🧠 Learning Pulse: Not run today → /nexus ogren tara (~3 min)`

---

## Generate Output

**Greeting:** "Good morning [name]. [today's date]"

**Pending status:**
- Clip/item count from pending.md
- Last lint: how many days ago (0-3 days = good ✅, 4-7 = medium ⚠️, 8+ = overdue 🔴)

**Today's Priorities (min 5, two sections — strict rule):**

### 👤 Your Tasks (Manual — do these first thing)
Things requiring your physical presence: sending messages, making payments, publishing posts, phone calls, filling forms.
- Min 2 items (max 3). Sorted by urgency/time-sensitivity.

### 🤖 My Tasks (Technical/AI — after manual tasks are done)
Things Claude will run: code, analysis, wiki updates, deployments, handler improvements.
- Min 3 items. Priority: active roadmap → sprint goal → P0 backlog.

**Alerts:**
- Idle leads 5+ days: "Lead [name] idle [N] days"
- Customer health alerts (🔴 At Risk / 🟡 Warning / milestone approaching)
- Roadmap risks (payment, auth, manual approval items)
- Open questions from overview.md

**Daily Rituals** (below priorities, separate block):
- LinkedIn post status (draft ready → show it; no draft → reminder)
- LinkedIn connection counter: weekly progress toward goal
- Comment counter: weekly progress

**Learning Pulse:** Include 🧠 block from step 12.

---

## Write

Update `wiki/state/cockpit.md` with today's priorities in this format:

```markdown
# Today — [YYYY-MM-DD]

## Today's Priorities

### 👤 Your Tasks (Manual — do these first)
- [ ] 1. [manual task — you physically do this]
- [ ] 2. [manual task]

### 🤖 My Tasks (Technical/AI — after manual tasks)
- [ ] 3. [technical task — Claude runs this]
- [ ] 4. [technical task]
- [ ] 5. [technical task]

## Daily Rituals
- [ ] 🔗 LinkedIn: [post day: "📌 11:45 — publish [format]" | not post day: "5 min — check profile visitors"]
- [ ] 👥 LinkedIn connections: [N]/15 this week
- [ ] 💬 LinkedIn comments: [N]/5 this week

## Alerts
- [alert 1 — idle lead, backlog risk, or open question]

## Quick Win
- [10-15 min achievable task]

## Marketing Output
_(empty — daily /nexus pazarlama outputs accumulate here)_

## Pending Outreach
_(empty)_

## Added Later
_(empty)_
```

---

## Setup Requirements

- `wiki/state/` directory with your state files
- `wiki/daily/` directory for daily logs
- `wiki/learning/daily-pulse/` for learning pulse files
- Optional: Gmail MCP (`mcp__gmail__gmail_daily_digest`) for inbox scan
- Optional: Active sprint file at `wiki/state/sprint-[date].md`

---

## Customization

- Adjust min priority count (default: 5 total, 2 manual + 3 AI)
- Change cadence thresholds in customer health checks
- Add/remove ritual items to match your workflow
- Swap LinkedIn tracker for your preferred social platform tracker
