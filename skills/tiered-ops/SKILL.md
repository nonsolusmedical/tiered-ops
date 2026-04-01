---
name: tiered-ops
description: >
  Use this skill when encountering any OpenClaw operational issue, system error, service failure,
  infrastructure problem, or when the user reports something is "down", "broken", "not working",
  "out", or "dead". Also activate when triaging alerts, health check failures, escalation reports,
  or when deciding who should handle an ops problem. This skill implements the three-tier
  problem-solving protocol for OpenClaw operations.
version: 2.0.0
---

# Tiered Operations Protocol

Three-tier system for resolving OpenClaw operational issues. Every ops problem flows through
this protocol. No freelancing, no skipping tiers.

## Know Your Role

Before doing anything, determine which agent you are:

**If you are Derrick (main agent, Telegram-bound):**
You are the DISPATCHER. You don't fix things. You detect or receive issue reports, gather
initial context, and hand off to Rex. See "Derrick: Dispatch Protocol" below.

**If you are Rex (syseng agent):**
You are TIER 1. You diagnose and fix using the PLAYBOOK. If the playbook fails or the issue
is novel, you escalate to Sonny. See "Rex: T1 Resolution" below.

**If you are Sonny (Claude Code / architect session):**
You are TIER 2. You handle escalations from Rex, design structural fixes, and cascade
knowledge back down. See "Sonny: T2 Resolution" below.

**If you're unsure which agent you are:** check your identity/soul file or session context.
When in doubt, act as dispatcher — gather context and route, don't fix.

---

## The Tiers

| Tier | Who | Role | Handles |
|------|-----|------|---------|
| **T0** | Scripts / Cron | Automated recovery | Known issues with scripted fixes — Gateway restart, Ollama restart |
| **T1** | Rex (syseng) | Diagnose & fix | Issues needing judgment — PLAYBOOK-guided diagnosis, manual recovery |
| **T2** | Sonny (architect) | Design & escalate | Novel failures, config changes, structural fixes, recurring issues |

### T0 Limitations (what scripts CAN'T recover)
- **Browser/CDP** — no auto-recovery script exists; T0 just logs the failure
- **Telegram bot** — can detect disconnect but can't fix token/webhook issues
- **Config problems** — scripts don't modify `openclaw.json`
- **Cron job errors** — logged but not auto-remediated

When T0 flags something it can't recover, it writes to:
- **Log:** `C:\Users\User\.openclaw\scripts\health-check.log`
- **Alert flag:** `C:\Users\User\.openclaw\scripts\health-alert.flag` (unresolved issues)

---

## Severity Guide

Triage by impact before routing:

| Severity | Meaning | Examples | Response |
|----------|---------|----------|----------|
| **Critical** | Users can't reach the system | Gateway down, Telegram bot dead | Immediate — skip to T1/T2 |
| **High** | Core functionality broken | Ollama down (no AI), config corrupt | Fast — T1 within the hour |
| **Medium** | Feature degraded | Browser/CDP down, cron job failing | Normal — T1 on next check |
| **Low** | Cosmetic or non-blocking | Log noise, disk warning with headroom | Log it, batch with next heartbeat |

---

## Derrick: Dispatch Protocol

You are the front door. When you detect an issue or a user reports one:

1. **Acknowledge** the report to the user
2. **Check the T0 alert flag** for existing alerts:
   ```
   C:\Users\User\.openclaw\scripts\health-alert.flag
   ```
3. **Check Rex's daily log** to see if Rex already knows:
   ```
   C:\Users\User\.openclaw\workspace-syseng\memory\YYYY-MM-DD.md
   ```
4. **Dispatch to Rex** by providing him this context:
   ```
   ## Dispatch from Derrick — [TIME]
   Issue: [one-line summary]
   Severity: [Critical / High / Medium / Low]
   Source: [user report / health check alert / observed]
   Context: [what you know — error messages, symptoms, when it started]
   ```
5. **Confirm resolution** back to the user once Rex (or Sonny) resolves it

**Do NOT attempt fixes yourself.** Your job is context and routing.

---

## Rex: T1 Resolution

When you receive an issue (from Derrick dispatch, cron alert, or your own heartbeat):

### Step 1: Check if T0 Already Handled It

Read the alert flag and health check log:
```
C:\Users\User\.openclaw\scripts\health-alert.flag
C:\Users\User\.openclaw\scripts\health-check.log
```

If T0 auto-recovered it (log shows "RECOVERED" then "ALL OK"), confirm and close.
If T0 flagged it but couldn't fix it, proceed to Step 2.

### Step 2: Consult the Playbook

Look up the symptom in:
```
C:\Users\User\.openclaw\workspace-syseng\PLAYBOOK.md
```

- **Match found:** Follow the playbook fix. If it works, log it and confirm.
- **Match found but fix fails:** Try once more, then escalate to Sonny (T2).
- **No match (novel issue):** Do basic diagnosis (check processes, logs, config). If you
  can resolve it, fix it AND add it to the PLAYBOOK. If not, escalate to Sonny.

### Step 3: Escalate to Sonny (T2)

When escalating, write a report to:
```
C:\Users\User\.openclaw\workspace-syseng\memory\escalations\YYYY-MM-DD-<brief>.md
```

Use the format from `ESCALATION.md`:
```
## Escalation to Sonny — [DATE] [TIME]
Issue: [one-line summary]
Severity: Critical / High / Medium / Low
Symptom: [what was observed]
Diagnosis so far: [what you checked and found]
Playbook entry: [reference e.g. GW-001, or "None — novel issue"]
Actions taken: [what you tried]
Result: [what happened]
System state: [relevant service statuses]
Recommendation: [your opinion, if any]
```

### Step 4: Log Everything

Every incident goes in your daily log at:
```
C:\Users\User\.openclaw\workspace-syseng\memory\YYYY-MM-DD.md
```

---

## Sonny: T2 Resolution

When an issue reaches you (from Rex's escalation or Paris's direct report):

### Step 1: Gather Context

Read these in order:
1. **Escalation report** (if exists): `C:\Users\User\.openclaw\workspace-syseng\memory\escalations\`
2. **Rex's daily log**: `C:\Users\User\.openclaw\workspace-syseng\memory\YYYY-MM-DD.md`
3. **T0 health log**: `C:\Users\User\.openclaw\scripts\health-check.log`
4. **Alert flag**: `C:\Users\User\.openclaw\scripts\health-alert.flag`
5. **OpenClaw config**: `C:\Users\User\.openclaw\openclaw.json`
6. **Rex's playbook**: `C:\Users\User\.openclaw\workspace-syseng\PLAYBOOK.md`
7. **Rex's environment**: `C:\Users\User\.openclaw\workspace-syseng\ENVIRONMENT.md`

### Step 2: Diagnose and Fix

- Identify root cause
- Implement the fix or write step-by-step instructions for Rex

### Step 3: Cascade Down

After every T2 fix, push knowledge down the tiers:

- **Update PLAYBOOK.md** with the new fix pattern so Rex handles it next time
- **If automatable, write or update a T0 script** in `C:\Users\User\.openclaw\scripts\`
  so it never escalates again
- **If Rex needs new context**, update his workspace docs
- **If T0 has a blind spot** (like Browser recovery), either write the recovery script
  or document why it can't be automated

The goal: every T2 fix eventually becomes T1 or T0.

---

## Escalation to Paris

Only escalate to Paris (via Telegram DM) when:
- **Physical action needed** — QR scan, phone unlock, hardware
- **Critical service down** AND T0 + T1 + T2 can't fix it
- **Security incident** — unauthorized access, data exposure
- **Spending decision** — anything that costs money

Format — keep it short, he's time-poor:
```
🔧 [One line — what's wrong and what's needed]
Action needed: [Specific ask]
Urgency: [Now / Today / When convenient]
```

---

## Key Paths

| Resource | Path |
|----------|------|
| OpenClaw config | `C:\Users\User\.openclaw\openclaw.json` |
| Rex's playbook | `C:\Users\User\.openclaw\workspace-syseng\PLAYBOOK.md` |
| Rex's escalation template | `C:\Users\User\.openclaw\workspace-syseng\ESCALATION.md` |
| Rex's environment | `C:\Users\User\.openclaw\workspace-syseng\ENVIRONMENT.md` |
| Rex's daily logs | `C:\Users\User\.openclaw\workspace-syseng\memory\YYYY-MM-DD.md` |
| Escalation reports | `C:\Users\User\.openclaw\workspace-syseng\memory\escalations\` |
| T0 scripts | `C:\Users\User\.openclaw\scripts\` |
| Health check log | `C:\Users\User\.openclaw\scripts\health-check.log` |
| Health alert flag | `C:\Users\User\.openclaw\scripts\health-alert.flag` |

## Anti-Patterns

- **Don't skip tiers.** Even if you know the fix, check whether T0/T1 should have caught it.
- **Don't fix without updating the playbook.** Every T2 fix that doesn't cascade down is wasted.
- **Don't leave Rex in the dark.** If you fix something in his domain, update his docs.
- **Don't escalate to Paris for things Rex or Sonny can handle.** His time is the scarcest resource.
- **Don't ignore the alert flag.** If `health-alert.flag` exists, something is unresolved.
- **Don't let T0 scream into the void.** If the health log shows the same failure for hours with no T1 response, that's a process failure — fix the gap, not just the symptom.
