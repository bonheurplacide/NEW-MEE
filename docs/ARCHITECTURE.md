# NEW ME — Initial Architecture

## Architecture direction

Start with a responsive web application and a separately structured API. Keep domain boundaries clear so native mobile clients can be added later without rewriting core business logic.

## Proposed repository layout

```text
new-me/
  apps/
    web/          # React + TypeScript client
    api/          # Express + TypeScript API
  packages/
    shared/       # Shared validation schemas and types
  docs/
    PRODUCT_VISION.md
    ROADMAP.md
    ARCHITECTURE.md
  tests/
  .gitignore
  README.md
```

This is a proposed structure, not an implemented application yet.

## Main domain areas

- Identity: accounts, sessions, authentication.
- Profiles: public profile fields and visibility preferences.
- Goals: goals, steps, status, and progress check-ins.
- Habits: schedules and completion records.
- Journals: private entries with strict access rules.
- Community: circles, membership, posts, comments, reports, and moderation.
- Learning: resources, reading plans, and discussions.
- Digital wellness: focus sessions and first-party app activity.
- AI assistance: user-requested plans and summaries with clear boundaries.
- Billing: optional subscriptions, introduced only after core value is proven.

## Security and privacy requirements

- Validate all input on the server.
- Enforce authorization on every private resource, not only in the UI.
- Store passwords using a modern password-hashing algorithm.
- Keep secrets in environment variables and never commit real credentials.
- Use secure transport and carefully configured cookies or token handling.
- Apply rate limits and abuse protections to authentication and community endpoints.
- Keep journals private by default and prevent community features from reading them.
- Provide account export/deletion workflows and documented retention rules.
- Collect the minimum data needed for each feature.
- Use explicit consent for optional sensitive data and device integrations.

## Community safety

Plan for report, block, mute, moderator review, content removal, appeals, and clear community standards. Age-appropriate protections and applicable legal requirements must be assessed before public community launch.

## Digital wellness constraints

The web client can track NEW ME activity and focus sessions. Cross-app device usage and app restrictions are not web-only capabilities. They require a native app, official operating-system APIs, platform-specific permission flows, and explicit user control.

## Architecture decisions still open

- Monorepo tooling and package manager.
- Database schema and migration strategy.
- Authentication/session strategy.
- Media storage provider and upload policy.
- Realtime transport, if needed.
- Hosting, backups, monitoring, and regional data requirements.

Record final decisions here as the project evolves.
