---
Title: Issues Folder Migration Plan — AGENTS.md I####-XX-<SLUG> Convention
Artifact: MIGRATION-PLAN
Version: 1.0
LastUpdated: 2026-12-22T05:30:00Z
Status: COMPLETED
DevCode: JD
---

# Migration Plan: Issues Folder → I####-XX-<SLUG> Convention

## 1. Overview

Migrate the existing `docs/issues/` folder from the current flat `IS####-<SLUG>-<TYPE>.md` convention to the new folder-per-issue `I####-XX-<SLUG>/` convention defined in `docs/issues/AGENTS.md`.

**Scope:** 5 existing issue groups (IS001–IS005), all currently flat files under `docs/issues/`.

**Dev Code:** `JD` (per user instruction).

---

## 2. Migration Mapping

Each existing issue is assigned a new serial and folder name. The serials are assigned **chronologically by stage order** (IS001→I0001, IS002→I0002, …), preserving the global max+1 rule. Each folder's artifacts are renamed to match the new naming scheme.

### Serial Assignment

| Old ID | New Serial | New Folder Name | Issue Type | Files Present |
|---|---|---|---|---|
| IS001 | I0001 | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION | CHANGE-REQUEST | ISSUE, FEASIBILITY-ASSESSMENT, ARCHITECTURE, IMPLEMENTATION-PLAN, TEST-PACKAGE |
| IS002 | I0002 | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE | CHANGE-REQUEST | ISSUE, FEASIBILITY-ASSESSMENT, ARCHITECTURE, IMPLEMENTATION-PLAN, TEST-PACKAGE |
| IS003 | I0003 | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION | CHANGE-REQUEST | ISSUE, FEASIBILITY-ASSESSMENT, ARCHITECTURE, IMPLEMENTATION-PLAN, TEST-PACKAGE |
| IS004 | I0004 | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE | CHANGE-REQUEST | ISSUE, FEASIBILITY-ASSESSMENT, ARCHITECTURE, IMPLEMENTATION-PLAN, REVIEW, TEST-PACKAGE |
| IS005 | I0005 | I0005-JD-PRIMA-STAGE-5-GO-LIVE | CHANGE-REQUEST | ISSUE, FEASIBILITY-ASSESSMENT, ARCHITECTURE, IMPLEMENTATION-PLAN, TEST-PACKAGE, TEST-EXECUTION |

> **Note on slugs:** These are derived from the stage names in `PRIMA-DEVELOPMENT-ROADMAP.md`. Each slug is kept short (~3 words) and uses uppercase kebab-case. The serial numbers are sequential and preserve chronological order.

---

## 3. File Renaming Matrix

The following table shows exactly how each file is renamed within its new folder.

### I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION/

| Old File (flat) | New File (in folder) |
|---|---|
| I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ISSUE.md | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ISSUE.md |
| I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-FEASIBILITY.md | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-FEASIBILITY.md |
| I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ARCHITECTURE.md | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ARCHITECTURE.md |
| I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-PLAN.md | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-PLAN.md |
| I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-TEST-PACKAGE.md | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-TEST-PACKAGE.md |

### I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE/

| Old File (flat) | New File (in folder) |
|---|---|
| I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-ISSUE.md | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-ISSUE.md |
| I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-FEASIBILITY.md | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-FEASIBILITY.md |
| I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-ARCHITECTURE.md | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-ARCHITECTURE.md |
| I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-PLAN.md | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-PLAN.md |
| I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-TEST-PACKAGE.md | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-TEST-PACKAGE.md |

### I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION/

| Old File (flat) | New File (in folder) |
|---|---|
| I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-ISSUE.md | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-ISSUE.md |
| I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-FEASIBILITY.md | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-FEASIBILITY.md |
| I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-ARCHITECTURE.md | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-ARCHITECTURE.md |
| I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-PLAN.md | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-PLAN.md |
| I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-TEST-PACKAGE.md | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-TEST-PACKAGE.md |

### I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE/

| Old File (flat) | New File (in folder) |
|---|---|
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-ISSUE.md | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-ISSUE.md |
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-FEASIBILITY.md | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-FEASIBILITY.md |
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-ARCHITECTURE.md | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-ARCHITECTURE.md |
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-PLAN.md | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-PLAN.md |
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-REVIEW.md | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-REVIEW.md |
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-TEST-PACKAGE.md | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-TEST-PACKAGE.md |

### I0005-JD-PRIMA-STAGE-5-GO-LIVE/

| Old File (flat) | New File (in folder) |
|---|---|
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-ISSUE.md | I0005-JD-PRIMA-STAGE-5-GO-LIVE-ISSUE.md |
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-FEASIBILITY.md | I0005-JD-PRIMA-STAGE-5-GO-LIVE-FEASIBILITY.md |
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-ARCHITECTURE.md | I0005-JD-PRIMA-STAGE-5-GO-LIVE-ARCHITECTURE.md |
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-PLAN.md | I0005-JD-PRIMA-STAGE-5-GO-LIVE-PLAN.md |
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-TEST-PACKAGE.md | I0005-JD-PRIMA-STAGE-5-GO-LIVE-TEST-PACKAGE.md |
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-TEST-EXECUTION.md | I0005-JD-PRIMA-STAGE-5-GO-LIVE-TEST-EXECUTION.md |

---

## 4. Content Updates Required

In addition to renaming files, the `ID:` metadata field in each `ISSUE.md` must be updated to match the new folder ID.

### 4.1 ISSUE.md Metadata Updates

| Old File | Old ID | New Folder | New ID |
|---|---|---|---|
| I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ISSUE.md | PRIMA-STAGE-1 | I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION/ | I0001-JD |
| I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE-ISSUE.md | PRIMA-STAGE-2 | I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE/ | I0002-JD |
| I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION-ISSUE.md | PRIMA-STAGE-3 | I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION/ | I0003-JD |
| I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE-ISSUE.md | PRIMA-STAGE-4 | I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE/ | I0004-JD |
| I0005-JD-PRIMA-STAGE-5-GO-LIVE-ISSUE.md | PRIMA-STAGE-5 | I0005-JD-PRIMA-STAGE-5-GO-LIVE/ | I0005-JD |

### 4.2 Cross-Reference Updates

All files within each folder that reference the old flat file paths (e.g., `docs/issues/I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ARCHITECTURE.md`) must be updated to reference the new folder paths (e.g., `Issues/I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION/ARCHITECTURE.md`).

Per AGENTS.md §1.5, cross-references use the full path:
```
Issues/I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION/ARCHITECTURE.md
```

### 4.3 Plan File Renames

The `-IMPLEMENTATION-PLAN.md` suffix becomes `-PLAN.md` per AGENTS.md §1. This is reflected in the renaming matrix above.

---

## 5. Execution Steps

### Step 1: Create folder structure
Create the 5 new folders under `docs/issues/`:
```
docs/issues/I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION/
docs/issues/I0002-JD-PRIMA-STAGE-2-ISSUE-TRIAGE/
docs/issues/I0003-JD-PRIMA-STAGE-3-DETECTOR-SUPERVISION/
docs/issues/I0004-JD-PRIMA-STAGE-4-ANALYTICS-GATE/
docs/issues/I0005-JD-PRIMA-STAGE-5-GO-LIVE/
```

### Step 2: Move and rename files
For each issue, move files from `docs/issues/` root into the new folder with new names per §3.

### Step 3: Update metadata and cross-references
For each moved file, update:
1. The `ID:` field in `ISSUE.md` to match new folder ID (§4.1)
2. All cross-references to old flat paths (§4.2)
3. The `Code:` field in frontmatter of other artifacts (ARCHITECTURE, FEASIBILITY, PLAN, TEST files) to use the new folder ID

### Step 4: Create .dev-config
Create `docs/issues/.dev-config` with:
```ini
dev.code=JD
```
Also create `.dev-config.example` as a template.

### Step 5: Update AGENTS.md references (if any)
Check if AGENTS.md contains references to the old flat file names and update them.

### Step 6: Verify
Verify that:
- All 5 folders exist with correct names
- Each folder contains its `ISSUE.md` and `PLAN.md`
- No loose `.md` files remain directly under `docs/issues/` (except AGENTS.md and this migration plan)
- All file names match the §1 allowed suffixes
- All `ID:` fields match their folder's full ID

---

## 6. Validation Checklist

After migration, run these checks:

- [ ] `docs/issues/` contains exactly 5 folders (I0001–I0005) + `AGENTS.md` + `MIGRATION-PLAN.md`
- [ ] Each folder has `-ISSUE.md` and `-PLAN.md` (both required)
- [ ] All file names follow `I####-JD-<SLUG>-<TYPE>.md` pattern
- [ ] No loose `.md` files under `docs/issues/` root (except AGENTS.md and MIGRATION-PLAN.md)
- [ ] All `ID:` fields in ISSUE.md files match folder IDs
- [ ] Cross-references in all files updated to new paths
- [ ] `.dev-config` created with `dev.code=JD`
- [ ] `.dev-config.example` created

---

## 7. Risk & Considerations

1. **Cross-references:** Many files reference each other by path (e.g., `docs/issues/I0001-JD-PRIMA-STAGE-1-PLATFORM-FOUNDATION-ARCHITECTURE.md`). All must be updated to avoid broken links. This is the highest-risk part.
2. **File content integrity:** Moving files must not alter content. Only rename, don't re-write.
3. **Slug length:** All slugs are kept within ~30 chars. Stage names map to short business-oriented slugs.
4. **Test-EXECUTION for IS005:** The Stage 5 test execution file is grandfathered; the migration preserves it.
5. **No duplicate serials:** Migration uses unique serials I0001–I0005, no conflicts.

---

## 8. Migration Verification Queries

After execution, run these to confirm:

```bash
# Verify folder structure
find docs/issues/ -type d -name "I*-*" | sort

# Verify all files in folders
find docs/issues/ -type f -name "I*-*-*.md" | sort

# Verify no loose files remain (excluding AGENTS.md and MIGRATION-PLAN.md)
find docs/issues/ -maxdepth 1 -type f -name "*.md" ! -name "AGENTS.md" ! -name "MIGRATION-PLAN.md" ! -name ".dev-config*" ! -name "*.example"
```

---

*Generated by Claude Code on 2026-12-22*

