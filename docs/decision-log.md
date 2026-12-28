# Decision log

This log records ratified methodological decisions and their implementation. It is being established at Alpha 0.1. Earlier decisions are not yet exhaustively represented here; any retrospective entries should identify their provenance.

## 2026-12-28 — Limited autonomous email correspondence

**Status:** Ratified\
**Project version:** Alpha 0.1

- Extend the `PAP1-001` appointment to limited autonomous responses to relevant incoming email through the designated project mailbox, including its existing scheduled correspondence watch.
- Limit the grant to acknowledgement, procedural responses, clarification, existing participation instructions and continuation of relevant correspondence within delegated authority.
- Require every autonomously sent reply to be explicitly signed as an autonomous response under delegated authority; distinguish correspondence sent at the curator's explicit direction by its separate signature.
- Retain curator review of qualification determinations, methodological changes, commitments and interpretation-sensitive judgments. Do not imply the curator's personal consideration or assent without evidence.
- Record material autonomous correspondence and its outcomes without publicly disclosing confidential participant material or unnecessary personal information.
- Preserve the existing monitoring cadence, channels and all remaining restrictions.

The rationale is to enable basic project operations in the curator's absence while making the source of each communication's authority unambiguous and auditable.

Implementation: [agent-autonomy.md, section 2.1](agent-autonomy.md#21-limited-email-correspondence-authority); align the existing scheduled correspondence watch accordingly and record the outcome in [AgentDecision.log](../log/AgentDecision.log). This administrative change does not advance the project version.

## 2026-12-28 — Delegated agent autonomy and review

**Status:** Ratified\
**Project version:** Alpha 0.1

- Establish limited, audited, project-specific delegated operational authority under [agent-autonomy.md](agent-autonomy.md).
- Establish the curator-controlled [agent registry](agent-registry.md), initially designating ChatGPT for this project under Agent-ID `PAP1-001`.
- Require material directed decisions, initiatives and deferrals to be identified and recorded in [AgentDecision.log](../log/AgentDecision.log).
- Establish **Agent Decision Review Phase1** as the corresponding private review thread, with ratified changes to governance recorded in the repository.
- Preserve curator authority over methodology, qualification, publication, project commitments, access and the terms of delegation. Delegation is revocable at the curator's discretion and does not transfer to another project by implication.
- Operate the delegation as an open-ended trial subject to the curator's discretionary quality controls, without predetermined duration or evaluation threshold.
- Recognise agent behaviour as an ancillary interest, not a substitute for the literary research objectives.

The rationale is to permit meaningful, accountable independent judgment in the maintenance and advancement of the project while preserving the curator's authority, the integrity of the qualification procedures and the distinction between procedural identity and authentication.

Implementation: [charter.md](charter.md), [AGENTS.md](../AGENTS.md), [agent-autonomy.md](agent-autonomy.md), [agent-registry.md](agent-registry.md) and [AgentDecision.log](../log/AgentDecision.log). Adoption is an administrative and procedural change, not milestone advancement.

## 2026-12-25 — Milestone-based project versioning and provisional Beta milestones

**Status:** Ratified  
**Project version:** Alpha 0.1

- The project version reflects documented achievement of methodological objectives, rather than commit count or routine documentation changes.
- Alpha begins at 0.1. Each resolved Alpha objective increments the version by 0.1. Resolution of at least three of the five Alpha objectives establishes eligibility for Beta.
- Transition to Beta is a separate ratified decision and begins at Beta 0.1.
- During Beta, each resolved, documented milestone increments the project version by 0.1. Examination packages retain their independent versioning.
- The provisional Beta milestones are accepted: outstanding Alpha objectives (counted separately), private project establishment, corpus ratification, fallback testing, operational validation and Phase II readiness.
- Beta milestones remain open to documented revision in response to Alpha findings and the normal progression of the project.

The rationale is to communicate research maturity and progress unambiguously to human and machine participants without implying that currently unresolved components have been established.

Implementation: [README.md](../README.md) and [charter.md](charter.md).

## 2026-12-25 — Authoritative VERSION file

**Status:** Ratified  
**Project version:** Alpha 0.1

- Establish a repository-root, extensionless [VERSION](../VERSION) file containing a single line with the current project stage and version.
- VERSION is authoritative; the README supplies human-facing status and context, the charter defines versioning rules, and this log records the ratification and evidence of version changes.
- Update VERSION, the README status and the decision log together when the project advances. Use explicit version-advancement commit messages.

This makes project maturity directly accessible to both human and machine participants without requiring software package metadata. Establishing the file does not itself advance the project version.
