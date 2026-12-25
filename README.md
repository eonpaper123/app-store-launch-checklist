# app-store-launch-checklist

An AI-agent workflow checklist for planning, building, and shipping a mobile app to the Apple App Store.

Adapted from the Xiaohongshu post 《Codex 做 App：从 Plan 到上架》 (based on freeCodeCamp's "Codexgram" walkthrough with Codex + Expo).
Original post: https://xhslink.cn/o/4d4N4IW1mtA

## What it covers

- Plan before code (`plan.md` is the contract; no vibe coding)
- Design system first, then screens; compare simulator screenshots against the design
- Reference stack: Expo, Codex, Clerk, Convex, Sentry
- App Store hard requirements: Sign in with Apple, account deletion, Privacy Policy & ToS, Support URL, real-device development build
- Monitoring after launch with Sentry (errors, structured logs, Session Replay, alerts)
- Acceptance order: Plan -> design system -> build -> device test -> legal pages -> submission -> monitoring

## Usage

See PREFLIGHT.md for the agent-verifiable pre-submission self-check list.

Copy `SKILL.md` into your agent's skills directory, e.g.:

```
~/.codex/skills/app-store-launch-checklist/SKILL.md
```

## License

MIT

