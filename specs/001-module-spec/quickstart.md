# Quickstart Guide: Multi-Module Spec-Kit Enhancement

**Feature**: 001-module-spec
**Date**: 2026-01-04
**Phase**: 1 - Design

This guide provides validation scenarios, setup instructions, and testing procedures for the multi-module spec-kit enhancement.

## Prerequisites

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Operating System | Windows 10, Ubuntu 20.04, macOS 12 | Latest stable versions |
| PowerShell | 5.1 | 7.0+ |
| Python | 3.8 | 3.11+ |
| Git | 2.25 | Latest stable |

### Repository Setup

1. **Initialize spec-kit** (if not already done):

```bash
# Run from repository root
.specify/scripts/powershell/init-repo.ps1
```

This creates:
- `.specify/` directory structure
- `.specify/memory/constitution.md` (root constitution)
- `.specify/templates/` (templates preserved)

2. **Verify structure**:

```bash
# Should see these directories
ls .specify/
  memory/
  templates/
  scripts/

# Constitution must exist
cat .specify/memory/constitution.md
```

---

## Validation Scenarios

### Scenario 1: Root-Level Command Execution

**Objective**: Verify commands work from project root (backward compatibility).

**Steps**:

```bash
# Navigate to repository root
cd /path/to/project

# Create a root-level feature
/speckit.specify "Add user authentication"

# Verify output location
ls specs/
  001-add-user-auth/
    spec.md
    checklists/
```

**Expected Results**:
- Feature spec created in `specs/001-add-user-auth/`
- Branch checked out: `001-add-user-auth`
- Constitution referenced from `.specify/memory/constitution.md`

**Validation**:
- ✅ Spec file exists at `specs/001-add-user-auth/spec.md`
- ✅ Branch name matches directory name
- ✅ No `.specify/` created in submodule

---

### Scenario 2: Subdirectory Command Execution

**Objective**: Verify commands create features in subdirectories.

**Setup**:

```bash
# Create module structure
mkdir -p src/backend/auth
mkdir -p src/frontend/user-profile

# Navigate to backend module
cd src/backend/auth
```

**Steps**:

```bash
# From subdirectory, create feature
/speckit.specify "Add JWT token refresh"

# Verify output location (from root)
cd /path/to/project
ls src/backend/auth/specs/
  001-add-jwt-refresh/
    spec.md
```

**Expected Results**:
- Working directory detected as `src/backend/auth`
- Feature spec created in `src/backend/auth/specs/001-add-jwt-refresh/`
- Branch checked out: `001-add-jwt-refresh`
- Constitution referenced from root (not local copy)

**Validation**:
- ✅ Spec file exists at `src/backend/auth/specs/001-add-jwt-refresh/spec.md`
- ✅ No `.specify/memory/constitution.md` in `src/backend/auth/`
- ✅ Global constitution used (check spec for constitution references)

---

### Scenario 3: Unified Constitution Access

**Objective**: Verify all commands reference single root constitution.

**Setup**:

```bash
# From root
cd /path/to/project

# Create root-level feature first
/speckit.specify "Add feature A"
```

**Steps**:

```bash
# From subdirectory
cd src/backend/auth

# Create subdirectory feature
/speckit.specify "Add feature B"

# Plan the feature
/speckit.plan
```

**Validation**:

```bash
# Check plan references root constitution
grep -i "constitution" src/backend/auth/specs/002-add-feature-b/plan.md

# Should reference:
# .specify/memory/constitution.md
# NOT:
# src/backend/auth/.specify/memory/constitution.md
```

**Expected Results**:
- All plans reference `.specify/memory/constitution.md` (root)
- No local constitution references found
- Constitution changes from any directory update root file

---

### Scenario 4: Global Feature Number Uniqueness

**Objective**: Verify feature numbers are unique across all modules.

**Setup**:

```bash
# Create features in different modules

cd /path/to/project
/speckit.specify "Root feature"
# Creates: 001-root-feature

cd src/backend
/speckit.specify "Backend feature"
# Creates: 002-backend-feature

cd src/frontend
/speckit.specify "Frontend feature"
# Creates: 003-frontend-feature
```

**Steps**:

```bash
# Verify no duplicates
find . -type d -name "003-*" | grep specs
# Should show only ONE match (from src/frontend)

# Try creating duplicate from backend
cd src/backend
/speckit.specify "Another backend feature"
# Should create: 004-another-backend-feature (not 003)
```

**Expected Results**:
- Feature numbers 001, 002, 003, 004 (no duplicates)
- Each module respects global number sequence
- No "001-" or "003-" duplicates found

**Validation**:
```bash
# Count each feature number
ls -d specs/*/ | cut -d'-' -f1 | sort -n | uniq -c
# Should show each number with count = 1
```

---

### Scenario 5: Parent-Child Spec Aggregation

**Objective**: Verify specs aggregated from working directory to root.

**Setup**:

```bash
# Create feature hierarchy
cd /path/to/project
/speckit.specify "Root API"
# specs/001-root-api/spec.md

cd src/backend
/speckit.specify "Backend Service"
# src/backend/specs/002-backend-service/spec.md

cd src/backend/auth
/speckit.specify "Auth Module"
# src/backend/auth/specs/003-auth-module/spec.md
```

**Steps**:

```bash
# From auth module (deepest)
cd src/backend/auth

# Run plan (should aggregate all 3 specs)
/speckit.plan

# Check plan includes context
grep "001-root-api" src/backend/auth/specs/003-auth-module/plan.md
grep "002-backend-service" src/backend/auth/specs/003-auth-module/plan.md
grep "003-auth-module" src/backend/auth/specs/003-auth-module/plan.md
```

**Expected Results**:
- Plan includes all 3 specs (auth module, backend parent, root)
- Specs ordered: auth module (local) → backend (parent) → root
- Sibling modules excluded (e.g., src/frontend specs not included)

**Validation**:
```bash
# Verify sibling exclusion
# (Assume src/frontend/specs/004-frontend-feature exists)
grep "004-frontend-feature" src/backend/auth/specs/003-auth-module/plan.md
# Should return NO MATCH (sibling excluded)
```

---

### Scenario 6: Concurrent Command Safety

**Objective**: Verify atomic operations handle concurrent command execution.

**Setup**:

```bash
# Open 3 terminals
# Terminal 1: Navigate to src/backend
# Terminal 2: Navigate to src/frontend
# Terminal 3: Navigate to root
```

**Steps** (run simultaneously in each terminal):

```bash
# Terminal 1
cd src/backend
/speckit.specify "Backend feature A"

# Terminal 2
cd src/frontend
/speckit.specify "Frontend feature A"

# Terminal 3
cd /path/to/project
/speckit.specify "Root feature A"
```

**Expected Results**:
- All 3 features created successfully
- Feature numbers unique: 001, 002, 003 (not all 001)
- No "directory exists" errors (retries on conflicts)
- Constitution updates atomic (no corruption)

**Validation**:

```bash
# Verify unique numbers
ls -d specs/*/ src/*/specs/*/ | cut -d'/' -f2 | cut -d'-' -f1 | sort -n

# Should see:
# 001
# 002
# 003
# (no duplicates)
```

---

### Scenario 7: Performance with Large Spec Count

**Objective**: Verify 2-second overhead requirement (SC-007) with 100+ specs.

**Setup** (scripted for efficiency):

```bash
#!/bin/bash
# create-many-features.sh

REPO_ROOT="/path/to/project"
NUM_FEATURES=100

cd $REPO_ROOT

for i in $(seq 1 $NUM_FEATURES); do
  # Distribute across modules
  MODULE=$(printf "%s" "$(( (i % 3) + 1))")
  case $MODULE in
    1) DIR="src/backend" ;;
    2) DIR="src/frontend" ;;
    3) DIR="src/shared" ;;
  esac
  
  # Create directory structure
  mkdir -p "$DIR/specs/$(printf "%03d-feature-$i" $i)"
  
  # Create minimal spec
  echo "# Feature: Feature $i" > "$DIR/specs/$(printf "%03d-feature-$i" $i)/spec.md"
done

echo "Created $NUM_FEATURES features"
```

**Steps**:

```bash
# Run setup script
bash create-many-features.sh

# Measure command overhead
time /speckit.specify "Test feature with many specs"

# Should complete in < 2s
```

**Expected Results**:
- `/speckit.specify` completes in < 2 seconds
- Spec aggregation uses cache (measurable on second run)
- No performance degradation with 100+ specs

**Validation**:

```bash
# Measure cached performance
time /speckit.specify "Second test feature"
# Should complete faster (< 1s) due to cache

# Verify cache hit
ls .specify/memory/spec-cache.json 2>/dev/null && echo "Cache exists" || echo "No cache"
```

---

## Testing Commands

### Unit Tests

Run unit tests for core components:

```bash
# From repository root
cd /path/to/project

# Run all unit tests
python -m pytest tests/unit/ -v

# Specific test suites
python -m pytest tests/unit/test_working_folder.py -v
python -m pytest tests/unit/test_spec_aggregation.py -v
python -m pytest tests/unit/test_feature_numbering.py -v
```

**Coverage Report**:

```bash
# Generate coverage report
python -m pytest tests/unit/ --cov=.specify/scripts/python --cov-report=html

# Open report
open htmlcov/index.html  # macOS
start htmlcov/index.html # Windows
xdg-open htmlcov/index.html # Linux
```

### Integration Tests

Run end-to-end integration tests:

```bash
# Multi-module workflow test
python -m pytest tests/integration/test_multi_module_workflow.py -v -s

# Concurrent command safety test
python -m pytest tests/integration/test_concurrent_commands.py -v -s

# Command API contract tests
python -m pytest tests/contract/test_command_api.py -v -s
```

### Contract Tests

Validate API behavior matches contract:

```bash
# All contract tests
python -m pytest tests/contract/ -v

# Verify working directory detection
python -m pytest tests/contract/test_command_api.py::test_working_directory_detection -v

# Verify spec aggregation
python -m pytest tests/contract/test_command_api.py::test_spec_aggregation -v
```

---

## Troubleshooting

### Issue: Constitution Not Found

**Symptom**: Error message "Root constitution not found"

**Solution**:

```bash
# Check constitution exists
ls .specify/memory/constitution.md

# If missing, run initialization
.specify/scripts/powershell/init-repo.ps1

# Verify location (must be at repository root)
pwd
git rev-parse --show-toplevel
# Both should show same path
```

### Issue: Feature Number Conflict

**Symptom**: Error "Feature directory already exists"

**Solution**:

```bash
# Check for duplicate numbers
find . -type d -name "001-*" | grep specs

# Remove local copy if duplicate exists
rm -rf src/backend/specs/001-existing-feature/

# Retry command
/speckit.specify "New feature name"
```

### Issue: Spec Cache Corruption

**Symptom**: Errors reading cached specs, stale data displayed

**Solution**:

```bash
# Clear cache
rm .specify/memory/spec-cache.json

# Rebuild cache (automatic on next command)
/speckit.plan

# Or manually rebuild cache
python .specify/scripts/python/rebuild_cache.py
```

### Issue: Working Directory Not Detected

**Symptom**: Command creates spec at root instead of subdirectory

**Solution**:

```bash
# Explicitly provide working directory
/speckit.specify "Feature name" src/backend/auth/

# Or navigate to directory first
cd src/backend/auth
/speckit.specify "Feature name"

# Verify current directory
pwd
# Should show: /path/to/project/src/backend/auth
```

---

## Next Steps

After validating all scenarios:

1. **Generate tasks**:

```bash
# From feature directory
cd specs/001-module-spec

# Generate task list
/speckit.tasks
```

2. **Implement**:

```bash
# Execute tasks
/speckit.implement
```

3. **Validate Implementation**:

```bash
# Run all tests
python -m pytest tests/ -v --cov=.specify/scripts/python

# Verify scenarios pass
python -m pytest tests/integration/ -v
```

---

## Success Criteria Validation

| Success Criterion | Validation Method | Expected Result |
|-----------------|-------------------|-----------------|
| **SC-001**: Developers can execute commands in subdirectories | Scenario 2 | Specs created in subdirectory `.specify/` structure |
| **SC-002**: All commands reference single root constitution | Scenario 3 | Plans reference `.specify/memory/constitution.md` |
| **SC-003**: Cross-module features planned with aggregated context | Scenario 5 | Plans include parent + root specs |
| **SC-004**: Team members work in assigned modules | Scenario 5 | Local specs shown, siblings excluded |
| **SC-005**: New members onboarded in < 30 minutes | All scenarios | Can run commands in module after 30 min setup |
| **SC-006**: Feature number conflicts prevented | Scenario 4 | Global uniqueness, no duplicates |
| **SC-007**: < 2s overhead for detection and loading | Scenario 7 | Commands complete in < 2s with 100+ specs |
| **SC-008**: No performance degradation with 100+ specs | Scenario 7 | Same performance as 10 specs (with cache) |

All criteria validated? Enhancement is ready for production use.
