# GitHub Commit Diff Bug — File Deletion Hidden by Rename Detection

## Summary

A file is deleted in a commit but GitHub shows **no trace of the deletion** in the
commit diff UI or REST API. The file simply vanishes.

## The Bug

**Commit:** [`023e073`](../../commit/023e073)

This commit deletes `SmallHeaderPatientInfoProfile.cs`, but:
- It does **not** appear as "removed" in GitHub's file list
- It does **not** appear in the commit diff sidebar
- The REST API omits it from the `files` array entirely
- There is no visible indication the file was deleted

## What Actually Happened (verified locally)

The commit performs **13** file operations:

```
D  .../Mapping/PatientHeader/SmallHeaderPatientInfoProfile.cs   ← INVISIBLE ON GITHUB
D  .../Mapping/PatientHeader/PatientHeaderPatientInfoProfile.cs
A  .../Mapping/PatientHeader/IPatientHeaderMapper.cs
A  .../Mapping/PatientHeader/PatientHeaderMapper.cs
A  .../Mapping/Shared/IContactMapper.cs
A  .../Mapping/Shared/IPatientMapper.cs
A  .../Mapping/Shared/IProvenanceMapper.cs
A  .../Mapping/Shared/IRedactedPatientMapper.cs
M  .../Mapping/Shared/MapBase.cs
M  .../Mapping/Shared/MapContactBase.cs
M  .../Mapping/Shared/MapPatientBase.cs
M  .../Mapping/Shared/MapPatientProvenanceBase.cs
M  .../Mapping/Shared/MapRedactedPatientBase.cs
```

## What GitHub Shows

The REST API returns only **12** files:

```bash
\$ gh api repos/matt-architect/github-rename-detection-bug-minimal/commits/023e073 \\
    --jq '.files | length'
12
```

GitHub's rename detection incorrectly pairs `SmallHeaderPatientInfoProfile.cs`
(deleted) with `IPatientMapper.cs` (added in a *different folder*) at 62%
similarity — caused by shared boilerplate license headers.

The result:
- `IPatientMapper.cs` shows as `"renamed"` from SmallHeader (incorrect — it's a new file)
- `SmallHeaderPatientInfoProfile.cs` has no standalone entry (its deletion is invisible)
- `IPatientHeaderMapper.cs` shows as `"added"` (this IS the actual replacement, but GitHub doesn't know)

## Expected Behavior

All 13 file operations should be visible. Either:
1. Don't apply rename detection that swallows a deletion into an unrelated file
2. Or show all files including the rename source in the sidebar

## Verification

```bash
git clone https://github.com/matt-architect/github-rename-detection-bug-minimal.git
cd github-rename-detection-bug-minimal

# Local git correctly shows 13 operations:
git diff --no-renames --name-status HEAD~1..HEAD | wc -l
# 13

# With rename detection: 12 (SmallHeader consumed)
git diff -M --name-status HEAD~1..HEAD | wc -l
# 12

# The incorrect rename pairing:
git diff -M --name-status HEAD~1..HEAD | grep SmallHeader
# R062 .../PatientHeader/SmallHeaderPatientInfoProfile.cs → .../Shared/IPatientMapper.cs
```

## Root Cause

Shared license/copyright boilerplate headers inflate content similarity between
unrelated files, causing git's rename detection to pair a deletion with a new file
in a completely different directory. GitHub then reports the new file as "renamed"
and drops the deletion entirely — making it impossible for users to see that a
file was removed.