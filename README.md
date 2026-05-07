# NEXUS AI Operator Handlers

> Claude Code skill handlers for solo AI entrepreneurs managing multiple products.

A suite of production-tested Claude Code handlers for operators running AI agencies or SaaS products without a team. Built on a CLAUDE.md-driven wiki architecture where all state is stored as markdown files, git-versioned, and cross-referenced.

Running daily since April 2026 with 60+ internal handlers. These 4 are the most broadly applicable.

---

## Handlers

| Handler | Command | What it does |
|---------|---------|-------------|
| [gunaydin](./gunaydin/SKILL.md) | `/nexus gunaydin` | Morning briefing: Gmail scan, 5+ prioritized tasks (Manual/AI split), sprint surface |
| [aksam](./aksam/SKILL.md) | `/nexus aksam` | Evening close: git auto-commit, day review, LinkedIn draft generation, tomorrow's goal |
| [ogren-tara](./ogren-tara/SKILL.md) | `/nexus ogren tara` | Daily AI learning pulse: scans 10 channels for Claude Code skills/plugins/MCPs |
| [geo](./geo/SKILL.md) | `/nexus geo scan <slug>` | GEO Sentinel: tracks brand visibility in AI search results, scores + action reports |

---

## Installation

### 1. Set up your dispatcher

These handlers use a `/nexus` dispatcher pattern. Add this to your `CLAUDE.md` or create a `.claude/commands/nexus.md`:

```markdown
# /nexus dispatcher

When user runs `/nexus <subcommand>`, read the matching handler file and follow its instructions exactly.

| Subcommand | Handler file |
|------------|-------------|
| gunaydin | .claude/skills/nexus-handlers/gunaydin/SKILL.md |
| aksam | .claude/skills/nexus-handlers/aksam/SKILL.md |
| ogren tara | .claude/skills/nexus-handlers/ogren-tara/SKILL.md |
| geo | .claude/skills/nexus-handlers/geo/SKILL.md |
```

### 2. Copy handler files

```bash
mkdir -p .claude/skills/nexus-handlers/{gunaydin,aksam,ogren-tara,geo}
cp gunaydin/SKILL.md .claude/skills/nexus-handlers/gunaydin/SKILL.md
cp aksam/SKILL.md .claude/skills/nexus-handlers/aksam/SKILL.md
cp ogren-tara/SKILL.md .claude/skills/nexus-handlers/ogren-tara/SKILL.md
cp geo/SKILL.md .claude/skills/nexus-handlers/geo/SKILL.md
```

### 3. Set up wiki structure

```bash
mkdir -p wiki/{state,daily,learning/daily-pulse}
mkdir -p wiki/state/geo-sentinel
touch wiki/log.md wiki/overview.md wiki/state/cockpit.md
```

### 4. Create your first domain profile

Edit `wiki/state/geo-sentinel/<your-slug>/profile.yaml` — see [geo/SKILL.md](./geo/SKILL.md) for the full schema.

---

## Architecture

```
.claude/
├── CLAUDE.md                    # Main wiki agent instructions
└── skills/nexus-handlers/
    ├── gunaydin/SKILL.md        # Morning briefing
    ├── aksam/SKILL.md           # Evening close
    ├── ogren-tara/SKILL.md      # Learning pulse
    └── geo/SKILL.md             # GEO tracking

wiki/
├── log.md                       # Append-only operation log
├── overview.md                  # Current state synthesis
├── state/
│   ├── cockpit.md               # Today's priorities (reset daily)
│   ├── session-checkpoint.md    # Tomorrow's goal (persists overnight)
│   └── geo-sentinel/            # GEO scan data
├── daily/                       # Daily logs (YYYY-MM-DD.md)
└── learning/
    └── daily-pulse/             # ogren-tara outputs (YYYY-MM-DD.md)
```

---

## Design Principles

**1. Operators, not engineers.** Handlers are written for people running a business, not debugging code. Every handler has a clear "do this" flow.

**2. Two-section priorities.** The gunaydin handler splits tasks into what *you* do (physical: send messages, make payments, publish posts) vs what *Claude* does (technical: code, analysis, deploy). This prevents context-switching.

**3. State as markdown.** All state lives in version-controlled markdown files. No database. No sync. Open in any text editor. Query with grep.

**4. Duplicate protection.** Every handler that runs once-per-day has built-in protection against double-firing (common with scheduled tasks).

**5. Zero telemetry.** All data stays local. No external service required except optional MCPs you explicitly add.

---

## Optional MCPs

| MCP | Handler | Purpose |
|-----|---------|---------|
| Gmail MCP | gunaydin | Inbox scan without browser |
| NotebookLM MCP | aksam | Knowledge archiving to long-term brain |
| Vercel MCP | aksam | Deploy dashboard snapshot |

None of these are required — handlers have fallbacks for each.

---

## License

MIT — see [LICENSE](./LICENSE)

## Author

[Umut Sahinkaya](https://github.com/UmutSahinkaya) — building AI-operated businesses with Claude Code since 2026.
