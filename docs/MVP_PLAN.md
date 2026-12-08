# DemandRadar — MVP delivery plan

## Goal
Demonstrate a credible end-to-end workflow for Indie founders, suitable for client portfolio demos. No claim of production readiness.

## v0.1 scope
Manual source intake; problem clustering; opportunity scoring; source links.

## Deferred integrations
Permitted data APIs and AI clustering. Clearly label simulated data and unavailable integrations. Never fabricate live results.

## Architecture
Next.js App Router, strict TypeScript, responsive accessible UI, domain logic separated from presentation, validated inputs, deterministic demo fixtures. Initial demo uses browser-local persistence where appropriate; production authentication, tenant isolation and MongoDB persistence are separate milestones. No secrets in public Git. Vercel-compatible deployment; avoid long-running workers in serverless routes.

## Milestones
1. Planning and acceptance criteria review.
2. Foundation: package configuration, layout, design tokens, lint and tests.
3. Core workflow: Manual source intake; problem clustering; opportunity scoring; source links.
4. QA: mobile, keyboard navigation, empty/error states, input validation, build and tests.
5. Release candidate: README, demo instructions, known limitations, Vercel preview; merge only after checks pass.

## Acceptance criteria
A visitor can complete the core workflow using seeded demo data without paid credentials. Invalid inputs are rejected; state changes are reflected in the UI and persist where supported. No private data or credentials are required. All external integrations are explicitly marked as demo or live. Build, lint and tests must pass before release.

## Git workflow
main (stable), develop (integration), docs/mvp-planning, feature/project-foundation, feature/domain-workflow, fix/*, release/v0.1.0. Conventional commits and reviewed PRs; no direct untested pushes to main.
