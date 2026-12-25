# Decision log

This log records ratified methodological decisions and their implementation. It is being established at Alpha 0.1. Earlier decisions are not yet exhaustively represented here; any retrospective entries should identify their provenance.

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
