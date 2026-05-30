# Dependency Map Rules

## Dependency types

- Predecessor: must finish before another item starts.
- Successor: depends on this initiative.
- Shared platform: multiple items require the same system or component.
- Integration: cross-system or cross-team coordination is required.
- Data: shared data model, migration, source, or reporting dependency.
- Vendor: external party controls timing or readiness.
- Approval: legal, compliance, security, finance, architecture, or executive signoff.
- Environment: test, release, infrastructure, or access dependency.
- Staffing: role or scarce expert dependency.

## Conflict checks

Flag when:

- A successor is scheduled before its predecessor.
- Multiple critical items rely on the same scarce dependency.
- A dependency lacks an owner.
- A fixed milestone depends on unfinished discretionary work.
- A vendor or approval dependency is treated as if it is controlled internally.
- Dependency confidence is low but milestone exposure is high.

## Output pattern

For each conflict, state: conflict, affected initiatives, constraint owner, sequencing implication, assumption, and decision question.
