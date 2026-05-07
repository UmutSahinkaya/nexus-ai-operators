---
name: nexus-aksam
description: Evening close handler — git check, day review, knowledge extraction, tomorrow's priorities, LinkedIn draft generation. Designed for solo AI operators.
---

# NEXUS Handler: aksam (Evening Close)

**What it does:** Structured end-of-day close for solo operators: auto-commits uncommitted work, reviews today's cockpit, extracts learnings, sets tomorrow's single goal, and optionally generates a LinkedIn draft.

**When to run:** Once per day at end of work session. Built-in protection prevents duplicate runs.

---

## `--kisa` flag (token-saving short mode)

`/nexus aksam --kisa`: Skip knowledge extraction steps. Only run git check + cockpit summary + log entry + cockpit reset. Notify: "Short mode: extraction skipped."

---

## Step 0 — Duplicate Run Protection (CRITICAL)

Read `wiki/log.md`. If entry matching `## [today's date YYYY-MM-DD]` with `aksam kapanis` already exists → STOP.

Notify user:
```
🛑 Evening close already ran today ([date]).
To avoid state corruption, not re-running.
Want to add something? I'll write it directly to cockpit.md / daily/[date].md.
For intentional re-run: "/nexus aksam --force"
```

If `--force` IS present: add `(force re-run)` note and continue.

**Why:** Running twice in one day overwrites the next day's cockpit state and shifts the date counter.

---

## Step 1 — Git Check (mandatory every aksam run)

Before closing, ensure nothing stays uncommitted overnight:

1. Run `git status --porcelain`
2. If output is non-empty (tracked or untracked changes):
   - Notify: "X files with uncommitted changes, committing and pushing."
   - Commit and push:
     ```bash
     git add -A
     git commit -m "chore: aksam auto-commit [YYYY-MM-DD]"
     git push
     ```
   - After commit+push: continue aksam flow.
3. If output is empty: continue directly.

---

## Read

1. `wiki/state/cockpit.md` — today's priorities and status
2. `wiki/daily/[today-YYYY-MM-DD].md` — today's daily log (if exists)
3. `wiki/log.md` — recent entries

---

## Generate

**1. Day review:**
- Extract completed and open tasks from cockpit "Today's Priorities" and "Added Later"
- Summarize Marketing Output and Pending Outreach sections
- List up to 3 open items as tomorrow's candidate priorities
- Short closing comment: what progressed, what got stuck, what's the first move tomorrow?

**2. LinkedIn baseline reminder (day-based):**
- **Sunday night:** "📌 Tomorrow (Monday) is baseline day — note your LinkedIn Connections count and enter it with `/nexus baseline [count]`"
- **Saturday night:** If week-end count not captured: "📌 Tonight is baseline day: enter your LinkedIn count → `/nexus baseline [count]`"
- **Other days:** No baseline reminder.

**3. LinkedIn morning draft (if tomorrow is a post day):**
- Determine tomorrow's day of week
- Post days: Monday ("Tested" format), Tuesday ("Learned" format), Thursday ("Surprising fact" format)
- If tomorrow is a post day: read your editorial calendar (`wiki/state/deliverables/linkedin-editorial-calendar.md`) for the week's next topic
- Generate one draft following these rules:
  - First line: strong hook or paradox (no "Hello LinkedIn family" openers)
  - Last sentence: must be a question
  - Link note: "→ [add link in first comment]" if applicable
  - Max 3-4 relevant hashtags
  - Time note: "📌 Publish tomorrow at 11:45 AM"
- Save draft to `wiki/state/linkedin-drafts/[tomorrow-YYYY-MM-DD].md`

---

## Write

**1. Append to today's daily log** (`wiki/daily/[today-YYYY-MM-DD].md`):

```markdown
## Evening Close — [YYYY-MM-DD]

### Completed Today
- [completed task 1]
- [completed task 2]

### Open / Carries Forward
- [open item 1]
- [open item 2]

### Closing Note
[1-2 sentences: what progressed, what's first tomorrow]
```

**2. Append to `wiki/log.md`:**
```
## [YYYY-MM-DD] nexus | aksam kapanis
```

**3. Update `wiki/state/session-checkpoint.md`** (overwrite):

```markdown
# Session Checkpoint — [YYYY-MM-DD]

## Tomorrow's Single Goal (REQUIRED — never leave blank)
[Sprint next-day goal OR mission backlog P0 item]

## This Week's Active Work
[P0/P1 items from mission backlog]

## Completed Today
[from cockpit.md]

## Tomorrow's Candidate Priorities (top 3)
1. [priority 1]
2. [priority 2]
3. [priority 3]

## Open Decisions (requires your input)
[items waiting on your decision]
```

**CRITICAL — Tomorrow's Single Goal:** This field cannot be blank. If unclear, stop and ask: "What will you do tomorrow? Please tell me the sprint goal." Evening close is not complete until this field is filled.

**4. Update roadmap:** Move completed priority checkboxes to `wiki/state/roadmap.md` "Done — This Month" section (meaningful completions only; skip ritual checkboxes).

**5. Reset cockpit.md** for tomorrow:

```markdown
# Tomorrow — [tomorrow's date YYYY-MM-DD]

## Priorities
_(will be filled by /nexus gunaydin tomorrow morning)_

## Added Later
_(empty)_
```

---

## Setup Requirements

- `wiki/state/cockpit.md` — today's state (written by gunaydin)
- `wiki/daily/` directory for daily logs
- `wiki/state/session-checkpoint.md` — for tomorrow's goal persistence
- `wiki/log.md` — append-only operation log
- `wiki/state/roadmap.md` — for done item tracking
- Optional: `wiki/state/deliverables/linkedin-editorial-calendar.md` for LinkedIn draft generation

---

## Customization

- Adjust LinkedIn post day schedule (default: Mon/Tue/Thu)
- Change git commit message format
- Add/remove sections from the closing report
- Disable LinkedIn draft generation if not needed (remove Step 3)
- Add NotebookLM push for knowledge archiving (see `ogren-push` handler)
