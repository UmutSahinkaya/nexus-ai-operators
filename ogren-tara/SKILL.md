---
name: nexus-ogren-tara
description: Daily AI learning pulse — scans 10 curated channels for Claude Code skills, plugins, MCP releases, and ecosystem news. Saves structured pulse to local wiki.
---

# NEXUS Handler: ogren-tara (Daily AI Learning Pulse)

**What it does:** Runs WebSearch across 10 curated AI learning channels, with emphasis on **Claude Code skill/plugin/repo radar**, and saves a structured daily pulse file to your wiki.

**When to run:**
- On-demand: `/nexus ogren tara`
- Recommended: daily or every few days to stay current

---

## Run: 10 WebSearch Queries (in order)

Run each query with WebSearch. Each covers a different source category.

**Query 1 — Nate Herk | AI Automation (YouTube):**
```
Nate Herk "AI Automation" youtube latest video 2026
```
→ Latest video title, date, 1-sentence takeaway

**Query 2 — awesome-claude-code (GitHub) — last 7 days:**
```
site:github.com hesreallyhim awesome-claude-code new skills plugins commits last week 2026
```
→ Recently added skill / plugin / resource (PR/commit-based)

**Query 3 — Anthropic / Claude Code Releases:**
```
anthropic claude code new features update release notes 2026
```
→ Latest announcement, command, or feature

**Query 4 — Community creators (Edmund Yong + Riley Brown):**
```
Edmund Yong OR "Riley Brown" claude code youtube 2026 latest
```
→ Latest content from these Claude Code creators

**Query 5 — General AI Builder News:**
```
AI automation tools builders entrepreneurs news 2026 claude code
```
→ 1-2 relevant general AI news items for solo builders

**Query 6 — GitHub trending: claude-code-skill repos:**
```
site:github.com "claude-code-skill" OR "claude code skills" trending new repository 2026
```
→ Recently opened or starred skill repos, notable topic tags

**Query 7 — Claude Code plugins + MCP servers:**
```
site:github.com "claude-code-plugin" OR "mcp-server" claude code 2026 new release
```
→ New plugin / MCP server releases and usage examples

**Query 8 — Reddit community posts:**
```
site:reddit.com r/ClaudeAI OR r/ClaudeCode "I built" OR "skill" OR "plugin" 2026
```
→ "I built X" community posts, Claude Code skill examples

**Query 9 — ClaudeLog + X/Twitter #ClaudeCode:**
```
claudelog.com OR site:twitter.com "#ClaudeCode" skill plugin 2026
```
→ Real-time community signals, viral skill/plugin tweets

**Query 10 — @ClaudeDevs (Anthropic official developer channel):**
```
site:x.com ClaudeDevs claude code update release 2026
```
→ Anthropic's official developer Twitter (@ClaudeDevs); primary source for Claude Code updates, API releases, developer guides. Manual follow: https://x.com/ClaudeDevs

---

## Evaluation: For each finding

- Relevant to your work? (yes / no / maybe)
- Directly applicable to your Claude Code setup? (skill, handler, MCP, workflow)
- Recency: new (last 7 days) / current (last 30 days) / older

---

## Output Format

```
🧠 Learning Pulse — [YYYY-MM-DD]
(Source: ogren-tara | 10 channels scanned, Claude Code focused)

📺 Nate Herk | AI Automation:
→ [video title or finding]
→ Takeaway: [1 sentence — what we learned, how it applies]

🔧 awesome-claude-code (last 7 days):
→ [new skill/plugin/resource]
→ Takeaway: [1 sentence]

🤖 Anthropic | Claude Code:
→ [new feature/announcement]
→ Takeaway: [1 sentence]

👨‍💻 Community (Edmund Yong / Riley Brown):
→ [latest content]
→ Takeaway: [1 sentence]

📰 AI Builder News:
→ [relevant item]
→ Takeaway: [1 sentence]

🆕 GitHub trending (claude-code-skill):
→ [new/starred repo]
→ Takeaway: [1 sentence — worth cloning?]

🆕 Plugins + MCP servers:
→ [new release]
→ Takeaway: [1 sentence]

🆕 Reddit (r/ClaudeAI + r/ClaudeCode):
→ ["I built X" example]
→ Takeaway: [1 sentence]

🆕 ClaudeLog + X #ClaudeCode:
→ [viral signal]
→ Takeaway: [1 sentence]

🆕 @ClaudeDevs:
→ [official update]
→ Takeaway: [1 sentence]

---
🎯 Top 3 Learnings Today:
1. [most valuable finding]
2. [second finding]
3. [third finding]

→ Saved: wiki/learning/daily-pulse/[date].md
```

---

## Write

Save the full pulse output to: `wiki/learning/daily-pulse/[YYYY-MM-DD].md`

If the directory doesn't exist, create it with a `README.md` on first run.

If a critical Anthropic/Claude Code feature was found → add a 1-line note to your main state/cockpit file.

---

## Not Found

If no results found for a source:
```
[Source name]: No new content detected today.
```
No error — continue with remaining queries.

---

## Setup Requirements

- Claude Code with WebSearch tool enabled
- `wiki/learning/daily-pulse/` directory (auto-created on first run)
- No API keys required (uses Claude Code's built-in WebSearch)

---

## Customization

- Add/remove queries to match your focus areas
- Change `2026` to the current year in queries
- Swap out content creators (Query 4) for others you follow
- Adjust save path to match your wiki structure
