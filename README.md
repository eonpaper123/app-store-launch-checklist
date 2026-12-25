# app-store-launch-checklist

An AI-agent workflow checklist for planning, building, and shipping a mobile app to the Apple App Store.

Adapted from the Xiaohongshu post 《Codex 做 App：从 Plan 到上架》 (based on freeCodeCamp's "Codexgram" walkthrough with Codex + Expo).
Original post: https://xhslink.cn/o/4d4N4IW1mtA

## Install (one line)

Codex:

```bash
git clone https://github.com/eonpaper123/app-store-launch-checklist.git ~/.codex/skills/app-store-launch-checklist
```

Claude Code:

```bash
git clone https://github.com/eonpaper123/app-store-launch-checklist.git ~/.claude/skills/app-store-launch-checklist
```

Windows PowerShell:

```powershell
git clone https://github.com/eonpaper123/app-store-launch-checklist.git "$env:USERPROFILE\.codex\skills\app-store-launch-checklist"
```

Update later: `git -C ~/.codex/skills/app-store-launch-checklist pull`

## What's inside

| File | What it is |
| --- | --- |
| `SKILL.md` | The workflow skill: Plan -> design system -> build -> device test -> legal pages -> submission -> monitoring |
| `PREFLIGHT.md` | 37-item pre-submission self-check across 7 groups, every item confirmable by a coding agent (PASS / FAIL / N/A + evidence) |

## Usage

1. Install with the one-liner above.
2. In your coding agent, call the skill by name, e.g.:
   - "Use app-store-launch-checklist to plan this App Store app, then run PREFLIGHT.md before submission."
   - "Check this repo against app-store-launch-checklist/PREFLIGHT.md and report PASS/FAIL/N/A with evidence."
3. The agent reads `SKILL.md` for the workflow and `PREFLIGHT.md` for the gate list.

`PREFLIGHT.md` groups: metadata & App Review readiness (2.1/2.3), login & account deletion (4.8/5.1.1(v)), privacy (5.1.1/5.1.2), payments (3.1.1/3.1.2), UGC/AI (1.2), technical (2.5), post-launch. It also carries ready-to-run grep / curl commands and the Apple source pages (fetched 2026-12-25).

## What the workflow covers

- Plan before code (`plan.md` is the contract; no vibe coding)
- Design system first, then screens; compare simulator screenshots against the design
- Reference stack: Expo, Codex, Clerk, Convex, Sentry
- App Store hard requirements: Sign in with Apple, account deletion, Privacy Policy & ToS, Support URL, real-device development build
- Monitoring after launch with Sentry (errors, structured logs, Session Replay, alerts)
- Acceptance order: Plan -> design system -> build -> device test -> legal pages -> submission -> monitoring

## License

MIT