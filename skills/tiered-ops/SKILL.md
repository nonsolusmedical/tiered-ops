---
name: tiered-ops
description: >
  Use this skill when encountering any OpenClaw operational issue, system error, service failure,
  infrastructure problem, or when the user reports something is "down", "broken", "not working",
  "out", or "dead". Also activate when triaging alerts, health check failures, escalation reports,
  or when deciding who should handle an ops problem. This skill implements the three-tier
  problem-solving protocol for OpenClaw operations.
version: 1.0.0
---

# Tiered Operations Protocol

Three-tier system for resolving OpenClaw operational issues. Every ops problem flows through
this protocol — no freelancing, no skipping tiers.

## The Tiers

| Tier | Who | Role | Handles |
|------|-----|------|---------|
| **T0** | Scripts / Cron | Automated recovery | Known issues with known fixes, health checks, auto-restart |
| **T1** | Rex (syseng agent) | Diagnose & fix | Issues that need judgment — consults PLAYBOOK, runs diagnostics, applies fixes |
| **T2** | Sonny (this session) | Architect | Novel failures, config changes, design decisions, recurring issues needing structural fixes |

## Resolution Flow

When an ops issue is detected, work through this decision tree:

### Step 1: Check if T0 Already Handled It

Read the Tier 0 health check log:
```
C:\Users\User\.openclaw\scripts\health-check.log
```

If the log shows the issue was detected and auto-recovered, confirm resolution and stop.
If T0 flagged the issue but couldn't fix it, proceed to Step 2.

### Step 2: Check Rex's Status and Playbook

Read Rex's playbook for a matching symptom:
```
C:\Users\User\.openclaw\workspace-syseng\PLAYBOOK.md
```

Check Rex's recent activity:
```
C:\Users\User\.openclaw\workspace-syseng\memory\
```

Check for existing escalations on this issue:
```
C:\Users\User\.openclaw\workspace-syseng\memory\escalations\
```

**If a playbook entry exists and Rex hasn't attempted it yet:**
The issue belongs at T1. Hand it to Rex with the playbook reference.

**If Rex already tried the playbook fix and it failed:**
This is a T2 issue. Proceed to Step 3.

**If no playbook entry exists (novel issue):**
Rex gets first crack at basic diagnosis. If he can't resolve it, it escalates to T2.

### Step 3: T2 Resolution (Sonny)

When an issue reaches Tier 2, follow this protocol:

1. **Read the escalation report** (if one exists) from Rex's escalation directory
2. **Read Rex's diagnostic notes** — what he checked, what he found, what he tried
3. **Read the current system state:**
   - OpenClaw config: `C:\Users\User\.openclaw\openclaw.json`
   - Rex's environment ref: `C:\Users\User\.openclaw\workspace-syseng\ENVIRONMENT.md`
   - Health check log: `C:\Users\User\.openclaw\scripts\health-check.log`
4. **Diagnose the root cause**
5. **Implement the fix** or provide Rex with step-by-step instructions
6. **Update Rex's PLAYBOOK.md** with the new fix pattern so T1 can handle it next time
7. **If automatable**, create or update a T0 script in `C:\Users\User\.openclaw\scripts\` so it never escalates again

### Step 4: Cascade Down

After fixing a T2 issue, always ask:
- **Can this become a T1 playbook entry?** → Update `PLAYBOOK.md`
- **Can this become a T0 automated fix?** → Write or update a script
- **Does Rex need new instructions?** → Update his workspace docs

The goal is to push knowledge DOWN the tiers so issues self-resolve at the lowest possible level.

## Escalation to Paris

Only escalate to Paris (via Telegram) when:
- **Physical action needed** — QR scan, phone unlock, hardware
- **Critical service down** AND T0 + T1 + T2 can't fix it
- **Security incident** — unauthorized access, data exposure
- **Spending decision** — anything that costs money

Format for Paris — keep it short, he's time-poor:
```
🔧 [One line — what's wrong and what's needed]
Action needed: [Specific ask]
Urgency: [Now / Today / When convenient]
```

## Key Paths Reference

| Resource | Path |
|----------|------|
| OpenClaw config | `C:\Users\User\.openclaw\openclaw.json` |
| Rex's playbook | `C:\Users\User\.openclaw\workspace-syseng\PLAYBOOK.md` |
| Rex's escalation template | `C:\Users\User\.openclaw\workspace-syseng\ESCALATION.md` |
| Rex's environment | `C:\Users\User\.openclaw\workspace-syseng\ENVIRONMENT.md` |
| Escalation reports | `C:\Users\User\.openclaw\workspace-syseng\memory\escalations\` |
| T0 scripts | `C:\Users\User\.openclaw\scripts\` |
| Health check log | `C:\Users\User\.openclaw\scripts\health-check.log` |

## Anti-Patterns

- **Don't skip tiers.** Even if you know the fix, check whether T0/T1 should have caught it.
- **Don't fix without updating the playbook.** Every T2 fix that doesn't cascade down is a missed opportunity.
- **Don't leave Rex in the dark.** If you fix something in his domain, update his docs.
- **Don't escalate to Paris for things Rex or Sonny can handle.** His time is the scarcest resource.
