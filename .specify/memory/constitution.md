<!--
SYNC IMPACT REPORT
===================
Version: 0.0.0 → 1.0.0
Change Type: MAJOR (Initial constitution creation)

Modified Principles:
- None (new constitution)

Added Sections:
- Core Principles: 5 principles defined
- Development Workflow
- Quality Gates
- Governance

Removed Sections:
- None

Templates Status:
✅ .specify/templates/plan-template.md - Verified alignment
✅ .specify/templates/spec-template.md - Verified alignment
✅ .specify/templates/tasks-template.md - Verified alignment
✅ .codebuddy/commands/speckit.specify.md - No agent-specific references found
✅ .codebuddy/commands/speckit.plan.md - No agent-specific references found
✅ .codebuddy/commands/speckit.tasks.md - No agent-specific references found
✅ .codebuddy/commands/speckit.implement.md - No agent-specific references found
✅ .codebuddy/commands/speckit.checklist.md - No agent-specific references found

Follow-up TODOs:
- None (all placeholders filled)

Rationale:
Initial constitution creation for SpecDrivenDev skills framework. This establishes the foundational governance for all spec-driven development processes.
-->

# SpecDrivenDev Constitution

## Core Principles

### I. Specification-First Development

Every feature MUST begin with a complete, implementation-agnostic specification before any code is written. The specification MUST capture user scenarios, functional requirements, and measurable success criteria. Implementation details (frameworks, languages, APIs) MUST be excluded from specifications to focus on WHAT and WHY, not HOW.

**Rationale**: Specifications written first prevent implementation bias, enable better design decisions, and ensure all stakeholders can review requirements without technical knowledge barriers.

### II. User Story Independence

Each user story MUST be independently implementable, testable, and deployable as a complete MVP slice. Stories MUST be prioritized (P1, P2, P3...) and should not have blocking dependencies on other user stories beyond foundational infrastructure.

**Rationale**: Independent stories enable incremental delivery, allow MVP validation early, and support parallel development without inter-story blocking.

### III. Requirements Testability

All requirements and success criteria MUST be measurable, unambiguous, and objectively verifiable. Vague language like "fast", "user-friendly", or "efficient" MUST be replaced with specific metrics (time, percentage, count). Specifications MUST pass quality validation before proceeding to planning.

**Rationale**: Testable requirements enable clear acceptance criteria, prevent implementation ambiguity, and allow objective verification of feature completion.

### IV. Phase-Gated Development

Development MUST follow strict phases: Specification → Planning → Tasks → Implementation. Each phase MUST complete validation gates before proceeding to the next. Constitution checks MUST occur before Phase 0 research and after Phase 1 design.

**Rationale**: Phase gates prevent technical debt accumulation, ensure design decisions are validated before implementation, and catch violations early when cheaper to fix.

### V. Complexity Justification

Any complexity beyond the simplest working solution MUST be explicitly justified in the implementation plan. Violations of constitution principles require documented rationale showing why simpler alternatives were insufficient.

**Rationale**: Complexity is the enemy of maintainability. Explicit justification prevents unnecessary abstraction and keeps designs as simple as possible while meeting requirements.

## Development Workflow

### Phase 1: Specification
- Generate feature specification from user input
- Create prioritized user stories (P1, P2, P3...)
- Define functional requirements with acceptance scenarios
- Establish measurable success criteria
- Validate specification quality with checklist
- Limit [NEEDS CLARIFICATION] markers to maximum 3 items

### Phase 2: Planning
- Complete Phase 0: Research to resolve all unknowns
- Complete Phase 1: Design (data model, contracts, quickstart)
- Evaluate constitution gates (ERROR if violations unjustified)
- Generate agent context updates for new technologies

### Phase 3: Task Generation
- Break down implementation into executable tasks
- Organize tasks by user story (not by technical layer)
- Mark parallelizable tasks with [P]
- Provide clear file paths for each task
- Define Foundational phase (blocks all user stories)
- Ensure each user story can be independently tested

### Phase 4: Implementation
- Execute tasks in dependency order
- Respect TDD approach if tests requested (write tests first, ensure they fail, then implement)
- Mark completed tasks in tasks.md
- Validate against checklists if they exist

## Quality Gates

### Constitution Check Gates
- **Pre-Phase 0**: Verify feature does not violate core principles
- **Post-Phase 1**: Re-verify after design decisions are made
- **Violations**: MUST be documented with justification or cause ERROR

### Specification Quality Gates
- No [NEEDS CLARIFICATION] markers remain (max 3 iterations to resolve)
- All mandatory sections completed
- Requirements are testable and unambiguous
- Success criteria are measurable and technology-agnostic
- Acceptance scenarios defined for all user stories

### Checklist Gates (Optional)
- If checklists exist, verify completion before implementation
- Allow user override to proceed with incomplete checklists
- Display completion status table (PASS/FAIL per checklist)

### Implementation Validation
- All tasks completed according to tasks.md
- Features match original specification
- Tests pass and meet coverage requirements
- Technical plan followed

## Governance

### Amendment Procedure
1. Constitution changes MUST update version according to semantic versioning:
   - MAJOR: Backward incompatible principle removals or redefinitions
   - MINOR: New principle/section added or materially expanded guidance
   - PATCH: Clarifications, wording, typo fixes, non-semantic refinements
2. Changes MUST be propagated to dependent templates and commands
3. All PRs MUST verify constitution compliance
4. Sync Impact Report MUST document version change and affected files

### Versioning Policy
- Initial version: 1.0.0 (this document)
- Follow semantic versioning (MAJOR.MINOR.PATCH)
- Last amended date MUST reflect when changes were made
- Ratification date represents original adoption

### Compliance Review
- Constitution supersedes all other practices and guidelines
- Every feature MUST pass constitution checks
- Complexity violations MUST be explicitly justified
- Use runtime guidance docs for specific implementation patterns

**Version**: 1.0.0 | **Ratified**: 2026-01-04 | **Last Amended**: 2026-01-04
