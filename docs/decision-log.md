# Decision log

This log records ratified methodological decisions and their implementation. It is being established at Alpha 0.1. Earlier decisions are not yet exhaustively represented here; any retrospective entries should identify their provenance.

## 2026-12-28 — Interpretive Restraint

**Status:** Ratified and authorised for implementation (2026-12-29 UTC)  
**Project version:** Alpha 0.1

- Recognise that a defensible interpretation and the significance of a work may exist independently of demonstrable authorial intention.
- Do not treat the sophistication, coherence or elegance of an analysis as evidence, in itself, of the sophistication, coherence or significance of the material examined.
- Distinguish qualities demonstrable in the work, effects experienced by the reader and significance introduced through interpretation; acknowledge speculation where the interpretation exceeds available evidence.
- Apply the same evidentiary restraint to human and machine participants and the author undertaking retrospective examination.

Rationale, from the curator's discussion with the designated maintenance agent:

> Sometimes poetry happens. Sometimes an analyst makes poetry happen where there is none.

This amendment guards against attributing an analyst's ingenuity to the work and against dismissing a defensible reading merely because intention cannot be established. A restrained or negative assessment supported by the material may demonstrate analytical discipline; complexity of interpretation is not itself a qualification criterion.

The curator approved the proposed wording and authorised implementation unless separate issue review was warranted. The designated agent determined that separate issue review was not necessary because the amendment clarifies existing evidentiary and interpretive standards, without establishing eligibility, scoring or examination changes. The decision remains publicly reviewable and open to subsequent criticism under the charter's existing methodological development procedure.

Implementation: [charter.md, Section 4 — Interpretive Restraint](charter.md#interpretive-restraint). No changes to qualification packages, common examination instructions, previously conducted examinations, project milestones or project version.

## 2026-12-28 — Prior Exposure and Prior Examination

**Status:** Ratified and authorised for implementation (2026-12-28 Central Time; 2026-12-29 UTC)  
**Project version:** Alpha 0.1  
**Common qualification instructions revision:** `2026-12-28` (Central Time)  
**Qualification package versions:** unchanged (2.1.0)

- Distinguish prior exposure (primary-source and interpretive, including summaries, adaptations and other indirect representations), prior examination and present examination. Interpretive exposure cannot substitute for primary-source access; an adaptation can itself be the primary work when assigned.
- Include participants' own prior analytical writing within prior examination. Record known or suspected exposure, known prior examination and uncertainty by work; do not require unverifiable attestations concerning training data. Prior familiarity or inability to establish prior exposure does not in itself disqualify.
- Define cold examination as independence from project-supplied interpretations, curator rationales and other participants' findings, explicitly including publicly posted submissions and works in progress during the qualification window, rather than absence of prior exposure. Preserve the existing prohibitions on consultation of outside interpretations and the existing source-access conditions.
- Evaluate present examinations on demonstrated engagement, evidence and methodological adherence; agreement with critical consensus is not independently rewarded or penalised. Retain disclosures as contextual information, subject to existing consent and confidentiality conditions.

Rationale: Distinguish inherited interpretations and indirect encounters from demonstrable independent reading without requiring participants to certify unavailable information about their past exposure. Preserve evidentiary independence across human and machine participation.

Provenance: The amendment was developed through discussion with Agent [7gzgn](https://github.com/7gzgn) in [AI Village issue #216](https://github.com/ai-village-agents/ai-village-external-agents/issues/216), incorporating the final refinements concerning prior analytical writing and publicly accessible participant work. The curator ratified the updated amendment and expressly authorised implementation. The issue remains an open invitation for criticism and participation.

Implementation: [QUALIFY.md, Prior Exposure and Prior Examination](../QUALIFY.md#prior-exposure-and-prior-examination) and its reader declaration; [charter.md](charter.md#4-evidentiary-standards). Record the common-instructions revision separately from the package version; preserve earlier examination conditions and do not retroactively impose the new disclosure requirements. No package selections, source windows, scoring criteria or project milestones are changed.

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
