---
name: app-store-launch-checklist
description: Plan, build and ship a mobile app to the Apple App Store with an AI coding agent. Use when a task involves Expo/React Native app development, App Store submission, Sign in with Apple, account deletion, privacy policy, support URL, TestFlight/development builds, or post-launch monitoring. Covers the Plan Mode interview, design-system-first UI, real-device builds, legal pages, and Sentry monitoring.
---

# App Store launch checklist (AI-agent workflow)

Derived from a freeCodeCamp-based walkthrough of building “Codexgram” with Codex + GPT-6 Astra + Expo.

## 1. Plan before code

- Enter Plan Mode; let the agent interview: idea, goal, features, screens, user flows, stack.
- Align scope, exit Plan Mode, write `plan.md`, then implement feature by feature.
- Do not start with vibe coding; a written plan is the contract.

## 2. Design system first

- Generate the full design + design system before screens.
- Build screens one by one against enlarged reference images.
- After implementation, screenshot the simulator and compare with the design; iterate until matching.

## 3. Stack (reference)

- Expo (project), Codex + GPT-6 Astra (implementation), Clerk (auth), Convex (backend + realtime DB), Sentry (monitoring).

## 4. App Store hard requirements

- If any third-party login (Google etc.) exists, **Sign in with Apple is required**.
- **Account deletion** entry is required.
- Privacy Policy and Terms of Service pages must be reachable.
- Support URL required.
- Landing + legal pages deployed as public URLs.
- Verify with a **development build** on a real device, not only simulator.

## 5. Monitoring after launch

- Users rarely email; they delete the app or leave one star.
- Sentry: catch errors, structured logs, Session Replay, real-time alerts.
- Test deliberately: force an error page and confirm capture/logs/alerts.

## 6. Acceptance order

Plan → design system → implementation → real-device test → legal pages → App Store submission → monitoring. Treat each stage as a gate; do not skip legal/monitoring because code “works”.

## Pre-submission self-check

Before submitting, run every item in PREFLIGHT.md (agent-verifiable checklist: metadata, login, account deletion, privacy, payments, UGC, technical, post-launch). Each item requires PASS/FAIL/N/A with evidence.

