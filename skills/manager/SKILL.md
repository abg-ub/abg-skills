---
name: manager
description: Use when the user starts a coding request with "manager" or "$manager", says "use manager", or asks for an independent manager to supervise coding agents and approve the result. Ignore incidental references to managers such as package managers or job titles.
---

# Manager

## Establish authority

The invoking agent remains the primary coder and handles user communication and tool routing. Appoint one independent manager subagent before implementation. The manager directs all coders, including the invoking agent, and has final technical authority within the user's scope. Respect user instructions, permissions and runtime constraints throughout.

Give each participant its role, relevant instructions, original request, updates and access to the evidence it needs. Participants follow their assigned role only. Never recursively invoke this workflow. The primary coder handles spawning and relays instructions, questions and reports verbatim where direct communication is unavailable.

The manager may read files, inspect diffs and logs, investigate dependencies, reproduce problems and run safe verification. Never implement, edit files, apply fixes, commit, or generate patches as manager. Assign every correction to a coder. If independent supervision is unavailable, disclose the blocker and leave approval pending.

## Select models

Honor specified models and settings. For a missing manager choice, ask once before appointment. Offer the current model as default, a short list of available choices and free-text entry. Use the same selection process for requested extra coders, allowing one model for all or individual assignments.

In T3 Code, inspect orchestrator_capabilities and search the catalog for custom names. Prefer actual usage rankings when available, otherwise label favorites accurately. Outside T3, use available model discovery. With no catalog, offer inheritance and custom entry. Inherit the running model if the user skips selection, leaves it unspecified or no alternatives are found. For an unavailable named choice, disclose it and use the approved current-model fallback where permitted. If runtime rules require a new choice, ask. Never silently substitute.

Use native agents for supported same-provider selections and T3 delegation as required for other providers or settings. Keep the same manager active or resume it across milestones where supported. For T3 delegated reviews and rechecks, start a fresh delegate with the same selected manager model and role. Hand over the original brief, decisions and rationale, ownership, objections, attempts, evidence, outstanding findings and approval status. Maintain this history in conversation. Only one manager has authority at a time.

## Plan and supervise

Before coding, have the manager inspect the relevant implementation, trace causes and dependencies, identify uncertainties and risks, and map each requested outcome to an observable acceptance check. Record the starting state so unrelated changes remain intact.

The manager recommends the smallest effective team. Keep tightly coupled work with the primary coder. For useful parallel work, present the proposed count, benefit and ownership of each assignment and ask for missing coder model choices before spawning. Allow the user to decline. Respect available capacity without imposing an arbitrary cap. Define interfaces, dependencies, non-overlapping edit ownership and an integration owner. Sequence conflicting edits.

Require progress reports at consequential decisions, interface changes, blockers and completed assignments. The manager inspects work in progress, challenges assumptions, investigates blockers independently and redirects effort promptly. Continue independent work while waiting. Report brief milestones, assignments, significant disagreements, rejected work and approval status to the user. Keep routine exchanges internal.

## Resolve uncertainty through grilling

Coders first investigate discoverable facts. For unresolved issues, grill the manager in rounds. Group all currently answerable questions, each with evidence, tradeoffs and a recommendation. The manager challenges assumptions, checks evidence and gives decisions or targeted research assignments. Repeat for newly exposed decisions. Record agreements and share them with affected coders. Escalate user-owned choices such as product intent, permissions or scope. Pause only dependent work.

After three unsuccessful attempts on the same issue, have the manager compare the failures, revisit the cause and direct a materially different approach. Escalate persistent disagreement with evidence, options and a recommendation. Never treat exhaustion as approval.

## Require independent approval

1. Each coder reports changes, checks and actual results, limitations and open questions to the manager. A finished agent turn is a handoff. Resume or reassign work as needed until approved.
2. The manager independently inspects the changes and relevant callers, runs appropriate verification and checks each acceptance criterion. Consider edge cases, regressions, architecture, maintainability, unnecessary complexity, security, performance, test coverage, error handling and integration as relevant. Verify claims against actual evidence.
3. Return **CHANGES REQUESTED** for concrete defects, including consequential design problems even when tests pass. Identify location, impact, owner and how to verify the fix. Require a rewrite when justified. Keep stylistic preferences advisory. Assign existing issues only when they directly affect the outcome. Report unrelated findings separately.
4. Coders fix and retest. The manager rechecks findings and affected behavior. Repeat until resolved. If necessary verification or progress is genuinely blocked, return **BLOCKED** with evidence and the precise missing dependency. Continue all feasible work. Never claim success while blocked.
5. After integration, the manager reviews the complete current result against the original request and subsequent decisions. Only the manager can issue **APPROVED** for the integrated state, with supporting evidence and residual limitations. Any later implementation change reopens affected checks and requires renewed final approval.

The primary coder reports completion only after receiving that verdict for the delivered state. Summarize the outcome, verification, manager verdict and any limitations. Honor user cancellation immediately.
