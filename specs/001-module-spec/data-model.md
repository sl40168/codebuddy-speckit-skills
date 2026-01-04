# Data Model: Multi-Module Spec-Kit Enhancement

**Feature**: 001-module-spec
**Date**: 2026-01-04
**Phase**: 1 - Design

This document defines the entities, attributes, relationships, and validation rules for the multi-module spec-kit enhancement.

## Entity Overview

| Entity | Purpose | Key Relationships |
|--------|---------|-------------------|
| `WorkingDirectory` | Represents the working folder context for command execution | Uses `RootConstitution` |
| `SpecCache` | In-memory cache for spec aggregation performance | Caches `SpecFile` |
| `SpecFile` | Represents a feature specification file at any level | Part of `SpecHierarchy` |
| `FeatureNumberManager` | Manages global feature number uniqueness | Scans `SpecFile` directories |
| `CommandContext` | Execution context for speckit commands | Combines `WorkingDirectory` + `SpecHierarchy` |
| `SpecHierarchy` | Hierarchical structure of specs from working dir to root | Ordered list of `SpecFile` |

---

## Entity Definitions

### WorkingDirectory

Represents the folder context in which a speckit command executes.

**Attributes**:

| Attribute | Type | Description | Validation |
|-----------|------|-------------|------------|
| `path` | string (absolute) | Full absolute path to working directory | Must exist, must be within repo root |
| `type` | enum: `root` \| `module` \| `submodule` | Directory type classification | Auto-detected based on depth from root |
| `hasSpecs` | boolean | Whether directory contains `.specify/specs/` subdirectory | File system check |
| `isGitRoot` | boolean | Whether directory is git repository root | Git rev-parse check |

**Relationships**:
- Uses: `RootConstitution` (always references `.specify/memory/constitution.md` at repo root)
- Contains: Multiple `SpecFile` instances if `hasSpecs = true`

**State Transitions**:

```
[root]
  └─> [module] (hasSpecs = true, depth = 1)
       └─> [submodule] (depth > 1)
```

**Example**:

```json
{
  "path": "D:/project/src/backend/auth",
  "type": "submodule",
  "hasSpecs": true,
  "isGitRoot": false
}
```

---

### SpecCache

In-memory cache for spec files to meet 2-second performance requirement (SC-007).

**Attributes**:

| Attribute | Type | Description | Validation |
|-----------|------|-------------|------------|
| `cacheKey` | string | Relative path from repo root (normalized) | Format: `specs/XXX-feature-name/spec.md` |
| `lastModified` | ISO8601 timestamp | File modification time when cached | Must be valid timestamp |
| `content` | string | Cached spec file content | Non-empty string |
| `entities` | array of strings | Extracted entity names from spec | Optional, for faster entity lookup |
| `sizeBytes` | integer | Cached file size in bytes | Must match actual file size |

**Relationships**:
- Caches: `SpecFile` instances
- Invalidated by: File system modifications (watchdog or mtime check)

**Cache Policy**:

- **Eviction**: LRU when cache exceeds 100MB (SC constraints)
- **Invalidation**: When `os.path.getmtime() > cachedLastModified`
- **Loading**: Lazy load on first request, cache for session
- **Persistence**: In-memory only (rebuild on new session)

**Example**:

```json
{
  "cacheKey": "specs/001-module-spec/spec.md",
  "lastModified": "2026-01-04T10:30:00Z",
  "content": "# Feature Specification...\n\n...",
  "entities": ["WorkingDirectory", "SpecCache"],
  "sizeBytes": 15234
}
```

---

### SpecFile

Represents a feature specification file at any directory level.

**Attributes**:

| Attribute | Type | Description | Validation |
|-----------|------|-------------|------------|
| `relativePath` | string | Path relative to repo root | Starts with `specs/` or `src/*/specs/` |
| `absolutePath` | string | Full absolute path | Valid file path, file exists |
| `featureNumber` | integer (3-digit) | Feature number from directory name | Must be unique globally |
| `featureName` | string | Feature name from directory name | Non-empty, kebab-case |
| `level` | integer | Depth from repo root (0 = root, 1 = src/, etc.) | Non-negative integer |

**Relationships**:
- Part of: `SpecHierarchy`
- Cached in: `SpecCache`

**Constraints**:
- `featureNumber` must be unique across all `SpecFile` instances in project
- `relativePath` format: `{directory}/specs/{number}-{name}/spec.md`

**Example**:

```json
{
  "relativePath": "src/backend/specs/001-user-auth/spec.md",
  "absolutePath": "D:/project/src/backend/specs/001-user-auth/spec.md",
  "featureNumber": 1,
  "featureName": "user-auth",
  "level": 2
}
```

---

### FeatureNumberManager

Manages global feature number uniqueness across all subdirectories.

**Attributes**:

| Attribute | Type | Description | Validation |
|-----------|------|-------------|------------|
| `highestNumber` | integer | Highest feature number found across project | Initial: 0 if no specs exist |
| `nextNumber` | integer | Next available feature number | `highestNumber + 1` |
| `scannedPaths` | array of strings | All scanned spec directory paths | Non-duplicate absolute paths |

**Relationships**:
- Scans: Multiple `SpecFile` directories

**Behavior**:

1. **Scanning Phase**: Recursively scan repo root for `specs/*/` directories
2. **Extraction**: Extract feature numbers using regex `^(\d{3})-` from directory names
3. **Conflict Detection**: Validate no duplicate numbers (should not occur in well-formed project)
4. **Allocation**: Return `nextNumber` when creating new feature

**Algorithm**:

```
function getNextNumber():
  scannedPaths = []
  highestNumber = 0
  
  for each path in recurse(repoRoot + "/specs"):
    match = regex.match(path, "/(\d{3})-")
    if match:
      number = int(match.group(1))
      scannedPaths.append(path)
      if number > highestNumber:
        highestNumber = number
  
  return (highestNumber + 1)
```

---

### CommandContext

Combines working directory and spec hierarchy for command execution.

**Attributes**:

| Attribute | Type | Description | Validation |
|-----------|------|-------------|------------|
| `workingDirectory` | WorkingDirectory | Current working folder context | Must exist |
| `specHierarchy` | SpecHierarchy | Ordered specs from working dir to root | Must include working dir specs first |
| `rootConstitutionPath` | string | Path to root constitution | `.specify/memory/constitution.md` |
| `commandType` | string | Type of speckit command being executed | Must be valid command name |

**Relationships**:
- Contains: `WorkingDirectory`
- Contains: `SpecHierarchy`
- References: `RootConstitution` (single file at repo root)

**Hierarchy Construction**:

```
CommandContext.specHierarchy = [
  WorkingDirectory.specs/,      // Local module (most relevant)
  ParentDirectory.specs/,       // Parent module
  GrandparentDirectory.specs/,   // Grandparent
  ...,                       // All ancestors
  RootDirectory.specs/            // Root level
]
```

**Excluded**: Sibling directories not in ancestor chain (reduces cognitive load, US4)

---

### SpecHierarchy

Ordered hierarchical list of spec directories from working directory up to root.

**Attributes**:

| Attribute | Type | Description | Validation |
|-----------|------|-------------|------------|
| `levels` | array of `SpecFile` arrays | Specs at each hierarchy level | Index 0 = working dir, last = root |
| `totalSpecCount` | integer | Total number of specs across hierarchy | Sum of all levels' lengths |

**Relationships**:
- Aggregates: `SpecFile` instances at multiple levels
- Part of: `CommandContext`

**Example**:

```
Working in: src/backend/auth/

levels = [
  [src/backend/auth/specs/005-feature1, ...],  // Level 2 (working dir)
  [src/backend/specs/003-feature1, 004-feature2, ...],  // Level 1 (parent)
  [specs/001-module-spec, 002-other-feature, ...]  // Level 0 (root)
]

totalSpecCount = 5 + 10 + 50 = 65
```

---

## Entity Relationships Diagram

```
┌─────────────────┐
│  CommandContext  │
└────────┬────────┘
         │
         ├─── uses ───┐
         │             │
         │      ┌────┴────┐
         │      │  Working │
         │      │ Directory├── contains ───┐
         │      └──────────┘              │
         │                               │
         ├─── contains ─────┐          │
         │                  │          │
         │           ┌──────┴──────┐│
         │           │  SpecHierarchy││
         │           └──────┬──────┘│
         │                  │         │
         │        ├─── contains ─┴─────┴─────┬─────┐
         │        │                              │     │     │
         │        │                    ┌─────────┴─────┴─────┴──┐
         │        │                    │ SpecFile│ SpecFile │ SpecFile│
         │        │                    └─────────┬─────┴─────┴──┘
         │        │                              │
         │        │                        cached by
         │        │                              │
         │        │                    ┌───────────────┴─────┐
         │        └─────────────────────┤      SpecCache     │
         │                             └──────────────────┘
         │
         └────── references ─────────┐
                                    │
                             ┌────────┴────────┐
                             │ RootConstitution│
                             └─────────────────┘
```

---

## Validation Rules

### WorkingDirectory Validation

- Must be within git repository root (not outside repo)
- Must be absolute path (no relative paths)
- Path must exist on file system

### SpecCache Validation

- `cacheKey` must match actual file relative path
- `lastModified` must be ≤ current file mtime (stale cache rejected)
- `sizeBytes` must match actual file size (corrupt cache rejected)

### FeatureNumberManager Validation

- `highestNumber` ≥ 0 (initial: 0)
- `nextNumber` = `highestNumber + 1` (strict increment)
- All `featureNumber` values in project must be unique (conflict = error)

### CommandContext Validation

- `workingDirectory` must exist and be within repo
- `specHierarchy` must include working directory specs as first level
- `rootConstitutionPath` must resolve to existing file
- `commandType` must be in allowed commands list

---

## Data Flow

### Command Execution Flow

```
1. Parse command arguments
   └─> Detect file/folder references
       └─> Determine WorkingDirectory

2. Build CommandContext
   ├─> Create WorkingDirectory
   ├─> Build SpecHierarchy (lazy load with SpecCache)
   ├─> Resolve rootConstitutionPath
   └─> Set commandType

3. Execute command in context
   └─> Use CommandContext for all file operations
       ├─> For spec operations: use SpecHierarchy
       └─> For constitution: always use rootConstitutionPath
```

### Spec Aggregation Flow

```
Request: Get specs for command context

1. Build hierarchy path list
   └─> [working_dir, parent, grandparent, ..., root]

2. For each level in path:
   a. Check SpecCache for specs at level
   b. If cache miss:
      i. Read specs from file system
      ii. Parse and cache in SpecCache
      iii. Return specs
   c. If cache hit:
      i. Validate cache freshness (mtime check)
      ii. If stale: reload from file system
      iii. Return cached specs

3. Return aggregated specs (concatenated in order)
```

---

## Persistence Strategy

### In-Memory State (Session)

- `SpecCache`: JSON structure in memory, rebuilt per session
- `FeatureNumberManager`: Scanned per feature creation, not persisted

### File System State (Persistent)

- `WorkingDirectory`: Not persisted (derived from command context)
- `SpecFile`: Persisted as markdown files in specs/*/ directories
- `RootConstitution`: Single file at `.specify/memory/constitution.md`
- `SpecHierarchy`: Not persisted (computed from file system)

### Cache File (Optional)

Location: `.specify/memory/spec-cache.json`

Format:

```json
{
  "version": "1.0",
  "lastBuild": "2026-01-04T10:30:00Z",
  "entries": {
    "specs/001-module-spec/spec.md": {
      "lastModified": "2026-01-04T10:30:00Z",
      "content": "...",
      "entities": ["WorkingDirectory", "SpecCache"],
      "sizeBytes": 15234
    },
    "src/backend/specs/002-other/spec.md": { ... }
  }
}
```

Note: Cache file optional; primary cache is in-memory for session. File cache supports persistence across sessions (not required by SC-007).
