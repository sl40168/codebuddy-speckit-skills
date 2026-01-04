# Feature Specification: Multi-Module Spec-Kit Enhancement

**Feature Branch**: `001-module-spec`
**Created**: 2026-01-04
**Status**: Draft
**Input**: User description: "@docs/Requirement.md - I would like to have a skills which will run in CodeBuddy IDE. This skills would be an enhancement for spec-kit while being used in a large project."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Directory-Aware Workflow (Priority: P1)

A developer working on a large enterprise project that is organized into multiple subdirectories (e.g., frontend, backend, shared) wants to execute spec-kit commands within a specific subdirectory context. When the developer runs a speckit command with a file or folder reference from a subdirectory, the system should detect that subdirectory and use it as the working folder for that command execution.

**Why this priority**: This is the core capability that enables all other multi-module scenarios. Without it, spec-kit cannot function effectively in large, modular projects.

**Independent Test**: A developer can navigate to `src/auth-service` and run `/speckit.specify "Add user login"`, and the system creates the feature spec under `src/auth-service/specs/` instead of the project root.

**Acceptance Scenarios**:

1. **Given** the developer is working in a subdirectory like `src/backend/auth`, **When** they run `/speckit.specify "Add user login"`, **Then** the feature spec is created under `src/backend/auth/specs/` with the branch `001-add-user-login`
2. **Given** the developer runs a command from the project root, **When** they execute `/speckit.specify "Add feature"`, **Then** the feature spec is created under the root `specs/` directory
3. **Given** a file path is provided to the command like `src/frontend/user-profile/`, **When** the command runs, **Then** the working folder is detected as `src/frontend/user-profile/` and used for that command execution
4. **Given** the working folder is set to a subdirectory, **When** any speckit command executes, **Then** all outputs (specs, plans, tasks, contracts) are created within that subdirectory's `.specify/` structure

---

### User Story 2 - Unified Constitution Management (Priority: P1)

A project lead wants to maintain a single source of truth for governance across all modules in the project. When any speckit command runs from any subdirectory, the system MUST reference the constitution located at the project root `.specify/memory/constitution.md` and never create or use a local copy in subdirectories.

**Why this priority**: A single constitution ensures consistent governance, compliance, and quality standards across all modules. Multiple copies would lead to drift and inconsistency.

**Independent Test**: From any subdirectory, when `/speckit.plan` runs, it references `d:/project-root/.specify/memory/constitution.md` for constitution checks regardless of the current working directory.

**Acceptance Scenarios**:

1. **Given** the constitution exists at `.specify/memory/constitution.md` in the project root, **When** any speckit command runs from any subdirectory, **Then** it references that single constitution file
2. **Given** a developer attempts to create a constitution in a subdirectory, **When** the system detects this action, **Then** it prevents creation and references the root constitution instead
3. **Given** a developer runs `/speckit.constitution`, **When** this command executes from any directory, **Then** it operates on the root constitution and propagates changes globally
4. **Given** the constitution is updated, **When** subsequent speckit commands run from any subdirectory, **Then** they immediately use the updated constitution

---

### User Story 3 - Cross-Module Spec Aggregation (Priority: P2)

A feature architect is planning a new feature that spans multiple submodules (e.g., authentication requires changes to backend API, frontend UI, and shared types). When a command needs to reference other specs from across the project, the system should aggregate all existing spec.md files from the working directory up to the project root to provide complete context.

**Why this priority**: This enables features that cross module boundaries by providing comprehensive context without requiring manual specification navigation.

**Independent Test**: When planning a feature from `src/backend/`, the system reads all spec.md files from `src/backend/specs/`, `src/specs/`, and `specs/` to provide complete context.

**Acceptance Scenarios**:

1. **Given** spec files exist at multiple levels (root, `src/`, `src/backend/`), **When** a command in `src/backend/` needs to reference other specs, **Then** it aggregates all spec.md files from the working directory to the root
2. **Given** a command needs to check for naming conflicts, **When** it aggregates specs, **Then** it considers all specs from the working directory level up to the root
3. **Given** a developer runs `/speckit.plan` from a subdirectory, **When** the plan is generated, **Then** it includes context from relevant specs at all parent levels
4. **Given** specs exist in sibling directories not on the path to root, **When** aggregation occurs, **Then** only specs on the path from working directory to root are included (siblings excluded)

---

### User Story 4 - Team Role Focused Development (Priority: P3)

A backend specialist developer wants to focus only on the backend module they own without being overwhelmed by the entire project's specifications. When they work within their module's subdirectory, they see and interact with specs from their local module and parent context hierarchy.

**Why this priority**: This improves developer productivity by reducing cognitive load and allowing specialists to focus on their domain expertise while maintaining awareness of parent module dependencies.

**Independent Test**: A backend developer working in `src/backend/auth/` sees specs from `src/backend/auth/`, `src/backend/`, and root levels when running speckit commands, forming a coherent parent-child context chain.

**Acceptance Scenarios**:

1. **Given** a developer is working in a specific subdirectory, **When** they run speckit commands, **Then** by default specs from working directory and all parent directories (up to root) are displayed as hierarchical context
2. **Given** a developer needs to reference specs from other modules (sibling directories), **When** they provide explicit cross-reference paths or flags, **Then** the system includes those additional specs
3. **Given** the project has 50+ specs across 10 modules, **When** a developer works in one module, **Then** their daily context includes their local specs and immediate parent context, not the entire project tree
4. **Given** a new team member joins the backend team, **When** they are onboarded to the `src/backend/auth/` module, **Then** they learn the module's specs within the context of their parent backend module, not the entire enterprise project

---

### Edge Cases

- What happens when no working folder reference is provided? (Use project root as default)
- What happens when the project root constitution doesn't exist? (Error with clear message)
- What happens when subdirectories have conflicting feature numbers? (Prevent conflicts, ensure global uniqueness across all subdirectories)
- What happens when a command is run from outside the git repository? (Error with clear guidance)
- What happens when a subdirectory has its own `.specify/` folder? (Warn and reference root constitution)
- What happens during concurrent command execution from different subdirectories? (Use atomic file operations with conflict detection, fail gracefully with retry guidance)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST detect the working folder from file/folder references provided in command arguments
- **FR-002**: System MUST use the project root directory as the working folder when no subdirectory reference is provided
- **FR-003**: System MUST execute speckit commands within the detected working folder using terminal single-task mode
- **FR-004**: System MUST maintain exactly ONE copy of the constitution at the project root `.specify/memory/constitution.md`
- **FR-005**: System MUST reference the root constitution from any subdirectory when executing speckit commands (except `speckit.constitution`)
- **FR-006**: System MUST prevent creation or use of local constitution copies in subdirectories
- **FR-007**: System MUST aggregate all existing spec.md files from the working directory up to the project root when commands need to reference other specs, using lazy loading with in-memory cache to ensure < 2 second overhead
- **FR-008**: System MUST exclude spec files from sibling directories not on the path to root during aggregation
- **FR-009**: System MUST validate that the project has been initialized with spec-kit before accepting module-level commands
- **FR-010**: System MUST provide clear error messages when the root constitution is missing or inaccessible

### Key Entities

- **Working Directory**: The folder context in which a speckit command executes (can be project root or any subdirectory)
- **Root Constitution**: The single, authoritative governance file at `.specify/memory/constitution.md` in the project root
- **Spec Hierarchy**: The nested structure of feature specifications distributed across the project directory tree
- **Feature Context**: The aggregated spec information from a working directory up to the root, used for planning and dependency analysis

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Developers can execute speckit commands within subdirectories and see outputs created in that subdirectory's `.specify/` structure
- **SC-002**: All speckit commands (except `speckit.constitution`) reference the single root constitution regardless of working directory
- **SC-003**: Cross-module features can be planned with aggregated spec context from the working directory up to root
- **SC-004**: Team members can work in their assigned modules without loading the entire project's specification context
- **SC-005**: New team members can be onboarded to specific modules in under 30 minutes using module-local specs
- **SC-006**: Feature number conflicts are prevented across the project when working in different subdirectories
- **SC-007**: No more than 2 seconds overhead for detecting working directory and loading root constitution
- **SC-008**: Projects with 100+ specs across 20 modules experience no performance degradation when running commands in subdirectories

## Clarifications

### Session 2026-01-04

- Q: When a team member runs `/speckit.constitution` from a subdirectory, should the system verify that the user has appropriate permissions to modify the global governance document? → A: Any team member can run `/speckit.constitution` from any directory; constitution has built-in amendment procedure in its content that governs how updates are approved
- Q: When aggregating specs across multiple directory levels, how should the system handle very large spec files or slow file I/O to meet the 2-second overhead requirement (SC-007)? → A: Lazy loading with in-memory cache: load spec contents on-demand and cache during command session for reuse
- Q: When determining the next feature number for a new spec, how should the system resolve conflicts? → A: Global uniqueness: check all subdirectories in the entire project for feature numbers, ensure no duplicates anywhere
- Q: What is the default context behavior when a developer is working in a subdirectory? → A: Local specs are part of parent context: for all commands, parent and grandparent directories should be considered along with working directory
- Q: What specific mechanism should prevent race conditions when multiple developers run speckit commands simultaneously? → A: Atomic file operations with conflict detection: use atomic writes, detect conflicts during feature number allocation or constitution updates, and fail gracefully with retry guidance

---

## Assumptions

- The project has been initialized with spec-kit and has a `.specify/` directory structure at the root
- Git repository exists at the project root (for branch management)
- File paths in command arguments can be absolute or relative to the current directory
- Project members have appropriate file system permissions to read/write in subdirectories
- The root constitution exists before module-level commands are executed (created during project initialization)
- Standard directory separator is used (forward slash for Linux/Mac, backslash for Windows)
- Constitution updates follow the amendment procedure defined within the constitution itself; any team member may initiate updates
