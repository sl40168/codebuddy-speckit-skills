# Research: Multi-Module Spec-Kit Enhancement

**Feature**: 001-module-spec
**Date**: 2026-01-04
**Phase**: 0 - Research & Technology Decisions

This document captures research findings, technology choices, and rationale for the multi-module spec-kit enhancement.

## Research Summary

All technical decisions have been researched and resolved. The enhancement leverages existing spec-kit PowerShell infrastructure with targeted Python additions for cross-platform compatibility.

---

## Decision 1: Working Directory Detection Strategy

**Decision**: Multi-level parsing with command argument analysis and fallback to current directory

**Rationale**:
- Provides maximum flexibility: supports explicit file/folder references, implicit current directory, and root default
- Aligns with FR-001 (detect from file/folder references) and FR-002 (use root as default)
- Existing PowerShell common.ps1 framework supports this pattern
- Git repository detection already available for root determination

**Alternatives Considered**:
1. Always use current directory (rejected: doesn't support subdirectory references)
2. Always use root (rejected: defeats multi-module purpose)
3. Environment variable only (rejected: requires manual configuration, less intuitive)

**Implementation Notes**:
- Parse command arguments for file/folder paths first
- Fallback to `Get-Location` (current directory) if no arguments
- Use `Get-RepoRoot` (existing function) for project root
- Return absolute paths to avoid relative path ambiguity

---

## Decision 2: Constitution Management & Access Control

**Decision**: Single root constitution with built-in amendment procedure; any team member can initiate updates

**Rationale**:
- Aligns with clarification Q1 answer: "Any team member can run `/speckit.constitution` from any directory"
- Constitution's internal amendment procedure (Constitution.md, §Governance) provides governance controls
- Prevents siloed constitution copies that would diverge (FR-004, FR-006)
- Supports agile governance without permission bottlenecks

**Alternatives Considered**:
1. Git branch protection only (rejected: doesn't cover local modifications)
2. Role-based access control (rejected: adds complexity not in spec)
3. Permission prompts before each update (rejected: friction, constitution should be living document)

**Implementation Notes**:
- All speckit commands reference `.specify/memory/constitution.md` relative to repo root
- `/speckit.constitution` operates on root file regardless of working directory
- Constitution's Amendment Procedure section (Governance §1) provides process guidance
- No explicit permission checks; rely on team practices and git workflow

---

## Decision 3: Spec Aggregation & Caching Strategy

**Decision**: Lazy loading with in-memory JSON cache; cache invalidated on file modification (watchdog)

**Rationale**:
- Meets 2-second overhead requirement (SC-007) for large projects (100+ specs)
- Lazy loading avoids loading unnecessary specs for commands that don't need aggregation
- In-memory cache provides <100ms retrieval for subsequent commands in same session
- File modification watching ensures cache freshness without manual invalidation

**Alternatives Considered**:
1. Load all specs every time (rejected: fails 2-second requirement with 100+ specs)
2. Pre-computed index only (rejected: doesn't provide full spec content for planning)
3. Database-backed cache (rejected: overkill, adds infrastructure dependency)

**Implementation Notes**:
- Cache structure: `{"path/to/spec.md": {"last_modified": ISO8601, "content": "spec text", "entities": [...]}}`
- Cache key: file path relative to repo root (enables cross-platform path normalization)
- Invalidation: `os.path.getmtime()` or `watchdog.Observer` for real-time updates
- Fallback to direct file read if cache entry missing or stale

**Performance Validation**:
- 100 specs × 10KB average = 1MB total
- Lazy load: read only working directory path specs (typically 5-10 specs = 50-100KB)
- Cache hit: JSON parse from memory (~5-10ms for 5-10 specs)
- Cache miss: file read + parse (~50-100ms per spec, acceptable for initial load)

---

## Decision 4: Feature Number Conflict Resolution

**Decision**: Global uniqueness across entire project with recursive directory scanning

**Rationale**:
- Aligns with clarification Q3 answer: "Global uniqueness across all subdirectories"
- Prevents duplicate "001-user-auth" in `src/backend/` and `src/frontend/`
- Supports cross-module feature references without ambiguity
- Matches unified constitution philosophy (single source of truth)

**Alternatives Considered**:
1. Path-local uniqueness only (rejected: allows duplicates, causes confusion)
2. Module prefixes (backend-001, frontend-001) (rejected: more complex, doesn't align with existing spec-kit numbering)
3. Database-backed numbering (rejected: overkill, git provides persistence)

**Implementation Notes**:
- Recursive scan: `Get-ChildItem -Recurse -Directory specs/*` at repo root
- Parse directory names with regex `^(\d{3})-` to extract feature numbers
- Track highest number across all modules
- Use `highest + 1` for new features
- Git remote branches also checked: `git ls-remote --heads origin | grep -E 'refs/heads/[0-9]{3}-'`

**Edge Cases Handled**:
- No existing features: start with 001
- Mixed naming: 001-feature, 002-other, 010-ten (numerical sort, not lexical)
- Deleted local specs still on remote: remote takes precedence for conflict detection

---

## Decision 5: Team Role Focused Context Filtering

**Decision**: Parent-child context hierarchy (working directory + parent + grandparent) for all commands by default

**Rationale**:
- Aligns with clarification Q4 answer: "Local specs are part of parent context"
- Provides coherent module-level view without overwhelming developers
- Automatic for all commands (no explicit flags needed)
- Sibling directories excluded unless explicitly referenced (reduces cognitive load)

**Alternatives Considered**:
1. Local-only by default (rejected: breaks US3 cross-module planning)
2. Always aggregate all specs (rejected: overwhelms developers, violates US4 intent)
3. Command-specific defaults (rejected: confusing UX, inconsistent behavior)

**Implementation Notes**:
- Build hierarchy list: `[working_dir, parent_dir, grandparent_dir, ..., root]`
- Filter specs: only include specs in hierarchy directories
- Sibling specs excluded unless referenced via `--include-path` flag
- Display order: working directory first (most relevant), then ascending to root

**Example**:
```
Working in: src/backend/auth/
Hierarchy: [src/backend/auth/, src/backend/, /]
Specs shown:
  - src/backend/auth/specs/* (local module)
  - src/backend/specs/* (parent module)
  - specs/* (root/project level)
NOT shown:
  - src/frontend/specs/* (sibling module, not referenced)
```

---

## Decision 6: Concurrent Command Execution Safety

**Decision**: Atomic file operations with conflict detection; graceful failure with retry guidance

**Rationale**:
- Aligns with clarification Q5 answer: "Atomic file operations with conflict detection"
- Simpler than global locking (no lock file management or deadlock risks)
- File-level atomicity well-supported: `open(..., 'w')` creates temp, `os.replace()` is atomic on most platforms
- Conflicts rare in practice (feature creation, number allocation not high-frequency)

**Alternatives Considered**:
1. Global lock file (rejected: adds complexity, deadlock potential, lock orphaning on crashes)
2. Database transactions (rejected: overkill, introduces external dependency)
3. No protection (rejected: violates Edge Case 6 requirement)

**Implementation Notes**:
- Feature number allocation: read current max, attempt to create `XXX-feature/`, if exists retry with new number
- Constitution updates: write to temp file, atomic rename to final location
- Spec writes: atomic file replacement; cache invalidated on modification
- Conflict detection: catch `FileExistsError`, `OSError`; provide clear message with retry suggestion

**Example Conflict Resolution**:
```
Attempt: Create 005-new-feature/
Error: Directory src/backend/specs/005-new-feature/ already exists
Action: Retry with 006-new-feature/
Reason: Another command created 005 concurrently
```

---

## Technology Stack Summary

### Primary Technologies

| Component | Technology | Version | Rationale |
|------------|------------|---------|-----------|
| Cross-platform file operations | Python | 3.8+ | `pathlib`, `os.path` for cross-platform path handling |
| Windows automation | PowerShell | 5.1+ | Native Windows integration, existing spec-kit scripts |
| Git operations | GitPython | 3.1+ | Pythonic git wrapper, cross-platform consistency |
| CLI argument parsing | argparse | stdlib | Built-in, sufficient for command parsing |
| File monitoring | watchdog | 2.1+ | Cross-platform file watching for cache invalidation |
| Testing | pytest | 7.0+ | Python standard, fixtures support, coverage integration |

### Supporting Libraries

| Library | Purpose | Notes |
|---------|---------|-------|
| `colorama` | Terminal colors | Windows compatibility for colored output |
| `pyyaml` | Configuration | YAML-based cache format if needed (JSON primary) |
| `pytest-cov` | Coverage reporting | Ensures test coverage meets quality standards |

### Platform Support Matrix

| Platform | PowerShell | Python | Git | Target |
|----------|-----------|--------|-----|--------|
| Windows 10/11 | ✅ 5.1+ | ✅ 3.8+ | ✅ 2.x+ | ✅ Primary |
| Linux (Ubuntu/Debian) | ✅ PowerShell 7+ | ✅ 3.8+ | ✅ 2.x+ | ✅ Supported |
| macOS | ✅ PowerShell 7+ | ✅ 3.8+ | ✅ 2.x+ | ✅ Supported |

---

## Performance Targets Validation

| Requirement | Target | Validation Strategy |
|-------------|---------|-------------------|
| Working directory detection | < 500ms | Unit test with 10-deep directory tree |
| Constitution loading | < 500ms | Unit test with 10KB constitution |
| Spec aggregation (cached) | < 100ms | Integration test with 10 cached specs |
| Spec aggregation (uncached) | < 1s | Integration test with 50 uncached specs |
| Feature number resolution | < 500ms | Integration test with 100 existing features |
| Total command overhead | < 2s | End-to-end test with typical workflow |

---

## Next Steps

**Phase 1: Design & Contracts**
1. Create data-model.md (entities: WorkingDirectory, SpecCache, FeatureNumberManager, etc.)
2. Define command API contracts in `contracts/command-api.md`
3. Generate quickstart.md with validation scenarios
4. Run agent context update script

**Phase 1 Deliverables**:
- `data-model.md` - Entity definitions and relationships
- `contracts/command-api.md` - Command execution API specification
- `quickstart.md` - Validation and testing scenarios
- Updated agent context for CodeBuddy integration
