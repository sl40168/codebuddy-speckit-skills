# Command Execution API Contract

**Feature**: 001-module-spec
**Date**: 2026-01-04
**Phase**: 1 - Design & Contracts

This document defines the API contracts for command execution with multi-module support.

## Overview

All speckit commands operate within a `CommandContext` that determines:
1. Working directory (where outputs are created)
2. Spec hierarchy (which specs are available for aggregation)
3. Constitution reference (always root)

---

## Core Command API

### 1. Detect Working Directory

**Endpoint**: `detect-working-folder.ps1` (internal function)

**Input**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$Arguments` | string[] | No | Command argument list (file/folder paths) |
| `$CurrentDirectory` | string | No | Current working directory (fallback) |

**Output**:

| Field | Type | Description |
|-------|------|-------------|
| `workingDirectory` | string (absolute) | Detected working directory path |
| `type` | enum: `root`\|`module`\|`submodule` | Directory type classification |
| `hasSpecs` | boolean | Whether directory contains `.specify/specs/` |
| `isGitRoot` | boolean | Whether directory is git repository root |

**Behavior**:

1. Parse `$Arguments` for file/folder references (first valid path used)
2. If no arguments: use `$CurrentDirectory`
3. Validate path exists and is within repo root
4. Return `WorkingDirectory` object

**Example**:

```powershell
# Called from: D:/project/src/backend/auth/
$result = Detect-WorkingFolder -Arguments @()

# Result:
@{
  workingDirectory = "D:/project/src/backend/auth"
  type = "submodule"
  hasSpecs = $true
  isGitRoot = $false
}
```

---

### 2. Build Command Context

**Endpoint**: `build-command-context.ps1` (internal function)

**Input**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$WorkingDirectory` | string | Yes | Absolute working directory path |
| `$CommandType` | string | Yes | Type of speckit command |

**Output**:

| Field | Type | Description |
|-------|------|-------------|
| `workingDirectory` | WorkingDirectory | Working directory context |
| `specHierarchy` | SpecHierarchy | Hierarchical spec list (working dir → root) |
| `rootConstitutionPath` | string | Path to root constitution |
| `commandType` | string | Command type echo |

**Behavior**:

1. Create `WorkingDirectory` object from path
2. Build `SpecHierarchy`:
   - Start at working directory, walk up to root
   - For each level, collect specs if `.specify/specs/` exists
   - Exclude sibling directories (only ancestor chain)
3. Resolve root constitution: `<repoRoot>/.specify/memory/constitution.md`
4. Return combined context

**Example**:

```powershell
$context = Build-CommandContext -WorkingDirectory "D:/project/src/backend/auth" -CommandType "speckit.plan"

# Result:
@{
  workingDirectory = @{
    path = "D:/project/src/backend/auth"
    type = "submodule"
    hasSpecs = $true
    isGitRoot = $false
  }
  specHierarchy = @(
    @("D:/project/src/backend/auth/specs/005-feature1/spec.md", ...),  # Level 2
    @("D:/project/src/backend/specs/003-feature1/spec.md", ...),  # Level 1
    @("D:/project/specs/001-module-spec/spec.md", ...)              # Level 0 (root)
  )
  rootConstitutionPath = "D:/project/.specify/memory/constitution.md"
  commandType = "speckit.plan"
}
```

---

### 3. Get Next Feature Number

**Endpoint**: `get-next-feature-number.ps1` (internal function)

**Input**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$RepoRoot` | string | Yes | Repository root path |

**Output**:

| Field | Type | Description |
|-------|------|-------------|
| `nextNumber` | integer (3-digit) | Next available feature number |
| `highestFound` | integer | Highest feature number found (for logging) |

**Behavior**:

1. Recursively scan `$RepoRoot/specs/` for all `XXX-feature/` directories
2. Extract numbers using regex `^(\d{3})-` from directory names
3. Find highest number
4. Return `highest + 1`

**Algorithm**:

```powershell
function Get-NextFeatureNumber($RepoRoot) {
  $highest = 0
  
  Get-ChildItem -Path "$RepoRoot/specs" -Recurse -Directory | ForEach-Object {
    if ($_.Name -match '^(\d{3})-') {
      $num = [int]$matches[1]
      if ($num -gt $highest) {
        $highest = $num
      }
    }
  }
  
  return @{
    nextNumber = $highest + 1
    highestFound = $highest
  }
}
```

**Error Cases**:

| Error | Condition | Recovery |
|-------|-----------|-----------|
| `FileNotFound` | No `specs/` directory exists | Create `specs/` directory, return 001 |
| `AccessDenied` | Permission denied scanning | Return error with guidance |

---

### 4. Execute Command in Context

**Endpoint**: `execute-in-context.ps1` (internal function)

**Input**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$CommandContext` | CommandContext | Yes | Built context object |
| `$CommandFunction` | scriptblock | Yes | Command logic to execute |

**Output**:

| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Whether command succeeded |
| `workingDirectory` | string | Directory where command executed |
| `outputPath` | string | Path to command output (if applicable) |
| `error` | string | Error message (if failed) |

**Behavior**:

1. Extract working directory from context
2. Change directory to working directory
3. Execute `$CommandFunction` (command-specific logic)
4. Command operates with:
   - `$WorkingDirectory` for output paths
   - `$RootConstitutionPath` for constitution access
   - `$SpecHierarchy` for spec aggregation (if needed)
5. Return result with working directory for verification

**Example**:

```powershell
$context = Build-CommandContext -WorkingDirectory "D:/project/src/backend/auth" -CommandType "speckit.specify"

$result = Execute-InContext -CommandContext $context -CommandFunction {
  param($WorkingDirectory, $RootConstitutionPath, $SpecHierarchy)
  
  # Command logic here
  $specPath = "$WorkingDirectory/specs/001-new-feature/spec.md"
  New-Item -Path $specPath -ItemType File -Value "# Feature Spec..."
  
  return @{success = $true; outputPath = $specPath}
}

# Result:
@{
  success = $true
  workingDirectory = "D:/project/src/backend/auth"
  outputPath = "D:/project/src/backend/auth/specs/001-new-feature/spec.md"
}
```

---

## Command-Specific Contracts

### speckit.specify

**Input**: Feature description (string)

**Context Behavior**:
- Detect working directory from file references
- Create new feature in `WorkingDirectory.specs/`
- Use `Get-NextFeatureNumber` for global uniqueness
- Write spec to `<WorkingDirectory>/specs/XXX-feature-name/spec.md`

**Outputs Created**:
- `<WorkingDirectory>/specs/XXX-feature-name/spec.md`
- `<WorkingDirectory>/specs/XXX-feature-name/checklists/` (if checklists generated)

**Example**:

```
Command: /speckit.specify "Add user authentication" src/backend/auth/
Context: WorkingDirectory = D:/project/src/backend/auth/
Output: D:/project/src/backend/auth/specs/006-add-user-auth/spec.md
```

---

### speckit.plan

**Input**: Feature branch or path

**Context Behavior**:
- Load spec from `WorkingDirectory.specs/XXX-feature/spec.md`
- Load constitution from `$RootConstitutionPath`
- Aggregate specs from `$SpecHierarchy` for context
- Generate plan in `WorkingDirectory.specs/XXX-feature/plan.md`

**Outputs Created**:
- `<WorkingDirectory>/specs/XXX-feature/plan.md`
- `<WorkingDirectory>/specs/XXX-feature/research.md`
- `<WorkingDirectory>/specs/XXX-feature/data-model.md`
- `<WorkingDirectory>/specs/XXX-feature/quickstart.md`

---

### speckit.tasks

**Input**: None (uses current feature)

**Context Behavior**:
- Load plan from `WorkingDirectory.specs/XXX-feature/plan.md`
- Use `$SpecHierarchy` for dependency analysis
- Generate tasks in `WorkingDirectory.specs/XXX-feature/tasks.md`

**Outputs Created**:
- `<WorkingDirectory>/specs/XXX-feature/tasks.md`

---

### speckit.implement

**Input**: None (uses current feature)

**Context Behavior**:
- Load tasks from `WorkingDirectory.specs/XXX-feature/tasks.md`
- Execute tasks in `WorkingDirectory`
- Reference `$RootConstitutionPath` for compliance checks

**Side Effects**:
- Creates source code files in `WorkingDirectory` (relative to module)
- Updates `WorkingDirectory.specs/XXX-feature/tasks.md` (marks tasks complete)

---

### speckit.constitution

**Input**: None

**Context Behavior**:
- **SPECIAL CASE**: Always operates on root constitution, ignores `WorkingDirectory`
- Loads `$RootConstitutionPath` from repo root
- Writes updates to `$RootConstitutionPath`
- Changes propagate globally (all modules see updates)

**Outputs Modified**:
- `<repoRoot>/.specify/memory/constitution.md` (always root)

**Note**: This is the only command that ignores working directory for output path.

---

## Error Responses

All errors follow this format:

```json
{
  "error": "ErrorTypeName",
  "message": "Human-readable error message",
  "details": {
    "workingDirectory": "path/to/working/dir",
    "rootPath": "path/to/repo/root",
    "suggestion": "Action to resolve error"
  }
}
```

### Error Types

| Error | Condition | HTTP Status | Recovery |
|-------|-----------|--------------|----------|
| `WorkingDirectoryNotFound` | Working directory doesn't exist | 404 | Create directory or specify valid path |
| `OutsideRepository` | Working directory outside git repo | 400 | Use directory within repository |
| `ConstitutionNotFound` | Root constitution missing | 404 | Run spec-kit initialization |
| `FeatureNumberConflict` | Feature number already exists | 409 | Retry with new number (automatic) |
| `CacheCorruption` | Spec cache invalid | 500 | Clear cache, rebuild |

---

## Performance Contracts

| Operation | Target | Measurement |
|-----------|---------|-------------|
| Working directory detection | < 500ms | Time from function call to return |
| Command context build | < 500ms | Including spec hierarchy scan (cached) |
| Feature number resolution | < 500ms | Scanning 100+ feature directories |
| Spec aggregation (cached) | < 100ms | Retrieving 10-20 cached specs |
| Constitution loading | < 500ms | Reading 10KB constitution file |

---

## Security Considerations

### Path Traversal Prevention

All file paths must be validated:
- Absolute paths required (no relative paths in outputs)
- Must be within repository root
- `..` segments rejected (normalize paths first)

### Concurrent Access

- Feature number allocation uses atomic create-or-retry
- Constitution writes use temp file + atomic rename
- Spec cache invalidated on modification (watchdog)

### Constitution Protection

- `/speckit.constitution` respects constitution's internal amendment procedure
- No permission checks (governance via amendment procedure)
- Git integration for audit trail (commits track constitution changes)

---

## Versioning

| Field | Version |
|-------|---------|
| API Version | 1.0 |
| Contract Date | 2026-01-04 |
| Backwards Compatible | Yes (within 1.x) |

Breaking changes will increment major version (2.0).
