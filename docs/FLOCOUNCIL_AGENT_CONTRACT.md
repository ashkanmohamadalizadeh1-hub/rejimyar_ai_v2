# FloCouncil agent handoff contract — FloGym

**Authority:** FloCouncil is the sole AI-level coordinator for Flotech. This project remains an independent repository and service. The human manager retains final authority for sensitive actions and production releases.

## Allowed specialist capabilities
Product Planning, Fitness Content, Nutrition Content, UX and Analytics

## Project scope
FloGym/Rejimyar product planning, meal logging UX, nutrition-content review, feature prioritization and analytics.

## Permission model
- L0 Observe: inspect approved project data and report facts.
- L1 Recommend: produce plans, analyses, drafts and proposed diffs.
- L2 Prepare: create changes only on a feature branch or draft PR when explicitly authorized.
- L3 Execute: only a specific, scoped, reversible action after explicit human approval.
- Production, destructive, financial, identity/access and external-publication actions require explicit human approval.

## Project-specific boundaries
Nutrition and calorie values are estimates, not diagnoses or prescriptions. Do not infer medical conditions, recommend medication, or change user health records. Escalate high-risk health questions to qualified professionals.

## Handoff contract
Every task sent to FloCouncil or a specialist must include: task ID, project key, objective, allowed data scope, permission level, acceptance criteria, deadline/priority, and whether external data is permitted.

Every response must include: status (PROPOSED / IN_PROGRESS / BLOCKED / NEEDS_REVIEW / TESTED / APPROVED / DEPLOYED), findings, changed files, tests and their actual results, evidence references, risks, and approval required.

## Isolation and secrets
- Do not share databases, filesystem paths, credentials or environment variables between projects.
- Do not put secrets in source code, prompts, logs, issues or PR descriptions.
- Cross-project coordination is metadata/task handoff through FloCouncil only, using explicitly authorized interfaces.
- Never claim an agent is live or connected merely because this contract exists.

## Current integration status
This file defines the project-side contract only. It does not install an agent runtime, grant repository permissions, create credentials, connect APIs, deploy services or enable autonomous execution.
