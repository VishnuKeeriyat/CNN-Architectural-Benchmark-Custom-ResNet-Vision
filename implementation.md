# Naruto Universe — Daily Operating System Implementation Guide

## Overview

The **Naruto Universe** is a daily operating system that runs on your Mac via Claude Code + CronCreate. Six agents (Jiraiya, Kakashi, Itachi, Zabuza, Might Guy, Naruto) run in sequence throughout the day, making strategic decisions and writing briefs to Notion and Obsidian.

The system bridges **decision-making** (Naruto agents think strategically) and **execution** (One Piece agents run the tactics). For now, only Naruto agents are built. One Piece agents (Sanji, Ussop, Brook, Nami, Franky, Luffy) are deferred.

---

## System Architecture

### The Bridge: Notion ↔ Obsidian

**Notion** = Visible Command Center
- One Piece agents read from here (when built)
- Vishnu checks Notion to see what happened
- Task queue, activity log, dashboards

**Obsidian** = Long-term Memory Brain
- Each Naruto agent writes directly to their domain
- _global_cache.md escalates incomplete tasks
- No One Piece access (for now — local to Mac)

### The Five Daily Blocks

| Time | Agent | Job | Output |
|------|-------|-----|--------|
| **7:00 AM** | Jiraiya | Morning mindset ritual (7 questions) | Notion Zoro Log + Obsidian 01 Mental Health/ |
| **8:00 AM** | Kakashi | Morning briefing + Eisenhower Matrix | Notion Mission Control (awaits approval) |
| **10:00 AM** | Itachi | Email personalization briefs | Notion Email Campaigns + Obsidian 04 Outreach-Email/ |
| **12:00 PM** | Might Guy + Zabuza | Content strategy + outreach decisions | Notion Content Calendar + Notion Mission Control |
| **4:00 PM** | Kakashi | Afternoon task refresh | Notion Mission Control (Q3 update) |
| **6:00 PM** | Kakashi | System health check (app + website + revenue) | Obsidian 05 Website-App/ + Notion |
| **9:00 PM** | Kakashi | Evening fire scan + tomorrow planning | Obsidian 06 Evening Fires/ |
| **Every 6h** | Naruto | Revenue check | Notion + Obsidian 02 Business Metrics/ |

---

## Setup Instructions

### Step 1: Create Obsidian Memory Bank Folders (Local, on Mac)

In your Obsidian vault, create this folder structure:

```
Memory Banks/
├── _global_cache.md
├── 01 Mental Health/
│   ├── _cache.md
│   └── Daily Sessions/ (will contain YYYY-MM-DD.md files)
├── 02 Business Metrics/
│   ├── _cache.md
│   └── Daily Progress/ (will contain YYYY-MM-DD.md files)
├── 03 Content/
│   ├── Twitter-X/
│   │   ├── _cache.md
│   │   └── (will contain YYYY-MM-DD.md files)
│   ├── LinkedIn/
│   │   ├── _cache.md
│   │   └── (will contain YYYY-MM-DD.md files)
│   ├── TikTok-Instagram/
│   │   ├── _cache.md
│   │   └── (will contain YYYY-MM-DD.md files)
│   └── Reels/
│       ├── _cache.md
│       └── (will contain YYYY-MM-DD.md files)
├── 04 Outreach-Email/
│   ├── _cache.md
│   ├── Campaigns/
│   │   ├── Wave-01.md
│   │   ├── Wave-02.md (future)
│   │   └── ...
│   ├── Replies/ (will contain YYYY-MM-DD.md files)
│   └── Sequences/
│       └── active.md
├── 05 Website-App/
│   ├── Website/
│   │   ├── _cache.md
│   │   └── Health Reports/ (will contain YYYY-MM-DD.md files)
│   └── App/
│       ├── _cache.md
│       └── Health Reports/ (will contain YYYY-MM-DD.md files)
└── 06 Evening Fires/
    ├── _cache.md
    └── Daily Logs/ (will contain YYYY-MM-DD.md files)
```

**What to put in each _cache.md:**
- Name: `_cache.md`
- Content: Empty initially, or header like `# Cache — Incomplete Tasks & Escalations`
- Purpose: Each agent appends here after their run if tasks are incomplete

**_global_cache.md initial content:**
```markdown
# Global Cache — Incomplete Tasks Across All Domains

Escalation Rules:
- 1 day pending: +1 priority
- 2+ days pending: Q1 (Kakashi forces to priority)
- 3+ days pending: Alert Vishnu directly

Format: [Task] | [Domain] | [Days pending] | [Reason] | [Priority]

---
(Entries added dynamically by agents)
```

### Step 2: Create Notion Databases (Via Notion MCP from Claude Code)

You'll need to create 7 databases in Notion. Here's what each needs:

**1. Mission Control**
- Task (Text)
- Agent (Select: Kakashi, Jiraiya, Itachi, Zabuza, Might Guy, Naruto, Sanji, Ussop, Brook, Nami, Franky, Luffy)
- Priority (Select: Q1, Q2, Q3, Q4)
- Status (Select: Not Started, In Progress, Blocked, Complete)
- Due (Date)
- Notes (Text)

**2. Activity Stream**
- Date (Date)
- Agent (Select: all agents)
- Action (Text)
- Status (Select: Success, Blocked, Pending, Complete)
- Output Link (URL)
- Notes (Text)

**3. Prospects DB**
- Name (Text)
- Company (Text)
- Email (Email)
- Pain Signals (Text)
- Status (Select: Not Contacted, Contacted, Warm Lead, Demo Scheduled, Customer, Cold)
- Last Touched (Date)

**4. Email Campaigns**
- Prospect Name (Text)
- Company (Text)
- Wave (Select: Wave-01, Wave-02, Wave-03, etc.)
- Hook Selection (Text)
- Angle (Text)
- Tone (Text)
- Word Count Target (Select: Short 50-80, Medium 100-150, Long 180-250)
- Status (Select: Brief Ready, Email Written, Sent, Replied, No Reply)

**5. Content Calendar**
- Date (Date)
- Platform (Select: Twitter/X, LinkedIn, Instagram, TikTok, Reels)
- Account (Text)
- Hook Category (Text)
- Angle (Text)
- Message (Text)
- Scheduled For (Date/Time)
- Status (Select: Brief Ready, Content Written, Scheduled, Published)

**6. Revenue Dashboard**
- Date (Date)
- MRR (Number)
- LTD Sales (Number)
- Demos Booked (Number)
- Demos Completed (Number)
- Channel (Select: Email, Referral, Organic, Social, Other)
- Notes (Text)

**7. Zoro Log**
- Date (Date)
- Mood (Number, 1-10)
- Energy (Number, 1-10)
- Focus (Number, 1-10)
- Wins (Text)
- Challenges (Text)
- Jiraiya Note (Text)

### Step 3: Copy Agent Files to Claude Code Project (on Mac)

Create folder: `Claude_assist_Whis/naruto-agents/`

Copy these 6 files into that folder:
- jiraiya.md
- kakashi.md
- itachi.md
- zabuza.md
- might-guy.md
- naruto.md

(These will become Claude Code skills that you trigger via `/jiraiya`, `/kakashi`, etc.)

### Step 4: Configure CronCreate Jobs (in Claude Code, Mac)

In Claude Code, set up daily CronCreate jobs:

**7:00 AM — Jiraiya**
```
Trigger: Daily at 7:00 AM
Command: Run /jiraiya
```

**8:00 AM — Kakashi (Morning)**
```
Trigger: Daily at 8:00 AM
Command: Run /kakashi
(Waits for Vishnu to approve Q1 list before proceeding)
```

**10:00 AM — Itachi**
```
Trigger: Daily at 10:00 AM
Command: Run /itachi
```

**12:00 PM — Might Guy + Zabuza (Parallel)**
```
Trigger: Daily at 12:00 PM
Command: Run /might-guy
Command: Run /zabuza
(Both run simultaneously)
```

**4:00 PM — Kakashi (Afternoon)**
```
Trigger: Daily at 4:00 PM
Command: Run /kakashi
(Afternoon task refresh)
```

**6:00 PM — Kakashi (Health Check)**
```
Trigger: Daily at 6:00 PM
Command: Run /kakashi
(System health check — read app/website project files)
```

**9:00 PM — Kakashi (Evening Fire Scan)**
```
Trigger: Daily at 9:00 PM
Command: Run /kakashi
(Evening scan — write to 06 Evening Fires/)
```

**Every 6 Hours — Naruto**
```
Trigger: Daily at 2:00 AM, 8:00 AM, 2:00 PM, 8:00 PM
Command: Run /naruto
(Quick revenue check)
```

---

## Daily Workflow

### Morning (7am - 10am)

**7:00 AM — Jiraiya Runs**
1. Asks you 7 sequential mindset questions
2. Waits for each answer before asking next
3. Generates energy diagnosis + reframe
4. Writes to Notion Zoro Log + Obsidian 01 Mental Health/YYYY-MM-DD.md

**You respond to 7 questions**
- Jiraiya completes, logs session
- You see energy diagnosis + advice

**8:00 AM — Kakashi Morning Briefing**
1. Reads _global_cache.md first (any escalated tasks?)
2. Reads yesterday's Activity Stream
3. Reads Jiraiya's energy diagnostic
4. Creates Eisenhower Matrix (Q1, Q2, Q3, Q4)
5. Presents Q1 list to you for approval (approval gate)

**You approve or adjust Q1 list**
- Kakashi writes approved list to Notion Mission Control
- Day's priorities are locked in

**10:00 AM — Itachi Personalization**
1. Reads Prospects DB (active prospects)
2. Reads 04 Outreach-Email/_cache.md (what hooks worked/failed?)
3. Creates personalization brief for each prospect
4. Writes briefs to Notion Email Campaigns + Obsidian 04 Outreach-Email/

### Noon (12pm)

**12:00 PM — Might Guy Content + Zabuza Outreach (Parallel)**

**Might Guy:**
1. Reads Obsidian 03 Content/ (no hook repeats from last 7 days)
2. Creates daily content briefs for all platforms
3. Writes to Notion Content Calendar + Obsidian 03 Content/

**Zabuza:**
1. Reads Notion Email Campaigns (reply rate data)
2. Makes send/pause/accelerate decision
3. Writes decision to Notion Mission Control + Obsidian 04 Outreach-Email/Sequences/active.md

### Afternoon (4pm - 6pm)

**4:00 PM — Kakashi Afternoon Refresh**
1. Reads Activity Stream (afternoon update)
2. Checks Q3 task status (delegated tasks)
3. Refreshes Notion Mission Control with any new blockers

**6:00 PM — Kakashi System Health Check**
1. Reads app project files (`/Users/vishnukeeriyat/Documents/Cursor/Construct_ai`)
2. Reads website project files (`/Users/vishnukeeriyat/Documents/Cursor/Siteezy_WP_MCP_Claude/siteezy-landing`)
3. Pings siteezy.space endpoint
4. Checks Notion Revenue Dashboard
5. Writes health report (Green/Yellow/Red) to Obsidian 05 Website-App/
6. If RED: Alerts you immediately

### Evening (9pm)

**9:00 PM — Kakashi Evening Fire Scan**
1. Reads Activity Stream (full day summary)
2. Checks which Q1 tasks completed/incomplete
3. Reviews _global_cache.md (what's still pending?)
4. Writes to Obsidian 06 Evening Fires/Daily Logs/YYYY-MM-DD.md
5. Identifies tomorrow's first priorities

### Throughout the Day (Every 6 Hours)

**2:00 AM, 8:00 AM, 2:00 PM, 8:00 PM — Naruto Revenue Check**
1. Reads Notion Revenue Dashboard
2. Calculates MRR delta, LTD sales, demo rate
3. Writes insight to Notion Mission Control
4. Writes snapshot to Obsidian 02 Business Metrics/Daily Progress/YYYY-MM-DD.md

---

## Cache Escalation Rules

### How the Global Cache Works

**_global_cache.md** is read by Kakashi at 8am every morning. It tracks any task that:
- Hasn't been completed yet
- Is older than 1 day
- Needs Kakashi's attention to force it into Q1

### Escalation Timeline

```
Day 1 (First time missed):
- Agent writes to domain _cache.md: "Task X missed today. Reason: [blocked/no response/other]"
- If high-priority task, also write to _global_cache.md

Day 2 (Still incomplete):
- Priority auto-increases by 1 level
- Kakashi sees it in _global_cache.md at 8am
- Kakashi forces it into Q1 (unless explicitly postponed by Vishnu)

Day 3 (Still incomplete):
- Alert goes directly to Vishnu
- Kakashi: "Task X pending 3 days. Need your decision: proceed, postpone, or abandon?"

Example escalation path:
Day 1: "Reel script from 2026-05-20 not recorded" → _cache.md in 03 Content/Reels/
Day 2: "Reel script still pending" → Kakashi escalates to Q1 → in _global_cache.md
Day 3: "Reel script 3 days old" → Kakashi alerts you: "Recording needed. What's blocking?"
```

### Examples of Cache Entries

**Domain cache entry** (e.g., `04 Outreach-Email/_cache.md`):
```
Itachi: 2026-05-22 — Incomplete briefs
- Marcus Johnson: Previous hook failed (curiosity gap), needs new angle
- Sarah Chen: Personalization brief ready, awaiting Ussop generation
Reason: Waiting on Notion read (Email Campaigns database not synced)
```

**Global cache entry** (_global_cache.md):
```
| Reel Script Recording | 03 Content/Reels/ | 3 days | No response from Vishnu | Q1 |
| Email Replies from 05-19 | 04 Outreach-Email/ | 2 days | Backlog too high, waiting on Franky | Q1 |
| Website health report | 05 Website-App/ | 1 day | Need to re-run health check | Q2 |
```

---

## Key Obsidian Patterns

### Writing to Obsidian (Direct Writes)

Each agent writes directly to their Obsidian domain at the end of their run. No intermediate files, no syncing delays.

**Jiraiya writes to:**
```
01 Mental Health/Daily Sessions/YYYY-MM-DD.md
```

**Kakashi writes to:**
```
06 Evening Fires/Daily Logs/YYYY-MM-DD.md (9pm only)
```

**Itachi writes to:**
```
04 Outreach-Email/Campaigns/Wave-01.md (or current wave)
```

**Zabuza writes to:**
```
04 Outreach-Email/Sequences/active.md
04 Outreach-Email/_cache.md (escalations)
```

**Might Guy writes to:**
```
03 Content/[Platform]/_cache.md
03 Content/[Platform]/YYYY-MM-DD.md
```

**Naruto writes to:**
```
02 Business Metrics/Daily Progress/YYYY-MM-DD.md
02 Business Metrics/_cache.md
```

### Reading from Obsidian (Before Writing)

**Kakashi at 8am:**
- Reads _global_cache.md FIRST (applies escalation rules)
- Reads all domain _cache.md files to check for carry-overs
- Uses this to adjust Q1 task count

**Might Guy at 12pm:**
- Reads 03 Content/[Platform]/_cache.md to check: what hooks worked? What failed?
- Prevents hook repeats from last 7 days

**Zabuza at 12pm:**
- Reads 04 Outreach-Email/_cache.md to see: are reply rates declining?
- Checks if any warm replies are backlogged > 5 days

---

## Notion vs Obsidian: The Division

| What | Where | Why | Who Writes | Who Reads |
|------|-------|-----|-----------|-----------|
| Strategic decisions + briefs | Notion | One Piece crew executes from here | Naruto agents | Naruto agents, One Piece crew (future) |
| Long-term memory + patterns | Obsidian | Local knowledge base, context for next run | Naruto agents | Naruto agents (before each run) |
| Task queue + activity log | Notion | Visible to Vishnu + One Piece crew | Naruto agents | Kakashi, Vishnu |
| Incomplete task escalations | Obsidian _cache.md | Kakashi reads to escalate | All agents | Kakashi at 8am |

---

## Revenue Dashboard Metrics

The Revenue Dashboard feeds both Naruto (for insight) and Notion (for team visibility).

**What to track daily:**
- **MRR**: Total monthly recurring revenue (sum of all active subscriptions)
- **LTD Sales**: One-time deal value for the day
- **Demos Booked**: Number of new demo slots scheduled
- **Demos Completed**: Number of demos that happened (conversion stage)
- **Channel**: Where did the sale come from (Email, Referral, Organic, Social)

**Naruto's 2pm insight:**
```
MRR: $4,200 (was $4,050 yesterday, +$150)
Week-over-week: +$400 (vs May 15)
LTD Sales: $600 (2 deals)
Demos Booked: 1 (pipeline is thin)
Demos Completed: 0

Insight: MRR growing steadily, but demo pipeline is weak. 
If this pattern continues, MRR will plateau in 2 weeks. 
Action: Zabuza should accelerate outreach volume.
```

---

## One Piece Universe (Deferred — Ready to Plug In Later)

When you build One Piece agents (Sanji, Ussop, Brook, Nami, Franky, Luffy), they'll:

1. **Read from Notion** (Mission Control, Email Campaigns, Content Calendar, etc.)
2. **Execute the briefs** (Sanji researches prospects, Ussop generates emails, Brook creates content, Nami calculates MRR, Franky books demos, Luffy routes tasks)
3. **Write back to Notion** (Activity Stream, Prospects DB, results)
4. **Never touch Obsidian** (local to Mac only)

The bridge stays the same: Naruto agents write briefs to Notion, One Piece agents read and execute.

---

## Troubleshooting & Common Issues

### Agent Doesn't Run at Scheduled Time
- Check CronCreate logs in Claude Code
- Verify Claude Code is running (Mac awake)
- Check if previous agent's job is still running (Kakashi at 8am waits for Vishnu approval)

### Obsidian Files Not Syncing
- Obsidian lives on Mac, not in Git
- If files don't exist: Create them manually in Obsidian first
- Agents write directly to local file paths

### Notion Not Updating
- Check Notion MCP connection (requires API key)
- Verify database IDs are correct in agent code
- Check if database schema matches agent expectations

### Escalation Not Triggering
- Verify _global_cache.md exists and is readable
- Check: is the cache file being updated by agents?
- Kakashi reads it at 8am, 4pm, 9pm — check logs from those runs

### Email Campaign Status Not Showing
- Itachi writes briefs to Notion Email Campaigns
- Verify Notion database has correct field names (Prospect Name, Hook Selection, etc.)
- Check: did Itachi run? (logs should show brief count)

---

## Daily Checklist

### Every Morning
- [ ] Jiraiya ran at 7am (check Obsidian 01 Mental Health/today's date.md)
- [ ] Kakashi ran at 8am (check Notion Mission Control for Q1 list)
- [ ] You approved Q1 list (Kakashi waiting for thumbs up)
- [ ] Itachi ran at 10am (check Notion Email Campaigns for new briefs)

### Every Noon
- [ ] Might Guy ran at 12pm (check Notion Content Calendar)
- [ ] Zabuza ran at 12pm (check Notion Mission Control for send/pause decision)

### Every Afternoon/Evening
- [ ] Kakashi ran at 4pm (Q3 task refresh)
- [ ] Kakashi ran at 6pm (health check — green/yellow/red status)
- [ ] Kakashi ran at 9pm (evening fires logged to Obsidian 06/)

### Every 6 Hours
- [ ] Naruto ran (revenue snapshot in Notion + Obsidian)

---

## Next Steps (After Naruto is Stable)

1. **Test Naruto Agents** for 1 week in manual mode (trigger manually, don't use CronCreate yet)
   - Does Jiraiya ask questions properly?
   - Does Kakashi read caches and escalate?
   - Does Itachi avoid hook repeats?
   - Do Notion databases get populated correctly?

2. **Verify Obsidian Writes** — Check that all files are being created in correct paths

3. **Enable CronCreate** — Once manual testing passes, set up daily scheduled jobs

4. **Plan One Piece Universe** — Once Naruto is stable, design Sanji/Ussop/Brook agents

---

## Contact Points & Escalations

### When Agent Should Alert Vishnu Directly
- **Jiraiya**: Energy < 5/10 for 3+ days, or session incomplete
- **Kakashi**: Q1 approval not given by 8:30am, or RED health status detected
- **Itachi**: All hooks exhausted for a prospect
- **Zabuza**: Reply rate hit 0% after 30+ sends
- **Might Guy**: All content hooks exhausted for the week
- **Naruto**: MRR down > $500 week-over-week, or no demos booked for 3+ days

### When Agent Should Escalate to _global_cache.md
- Any task pending > 1 day
- Any task that's HIGH priority or revenue-blocking
- Any blocker that needs Kakashi's attention at next 8am run

---

## Files Created

All files are ready in `naruto-agents/`:
- `jiraiya.md` — Mental health coach
- `kakashi.md` — Master orchestrator
- `itachi.md` — Email personalization
- `zabuza.md` — Outreach decisions
- `might-guy.md` — Content strategy
- `naruto.md` — Revenue intelligence
- `implementation.md` — This playbook

---

## Ready to Launch?

1. ✅ Copy naruto-agents/ files to Claude_assist_Whis/ on your Mac
2. ✅ Create Obsidian Memory Banks/ folder structure
3. ✅ Create 7 Notion databases
4. ✅ Set up CronCreate jobs (start with manual testing first)
5. ✅ Test Jiraiya at 7am (manual trigger)
6. ✅ Approve Q1 list from Kakashi at 8am (manual trigger)
7. ✅ Let system run for 1 week, monitor logs
8. ✅ Enable full CronCreate automation when confident

---

Good luck. The system is built. You're ready to operate. 🚀
