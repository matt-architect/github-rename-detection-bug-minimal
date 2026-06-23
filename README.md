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

**Identical license/copyright boilerplate makes up the majority of these short
files, inflating git's content-similarity score between two functionally-unrelated
files above the 50% rename threshold.** GitHub faithfully applies git's standard
rename detection, so it treats the deleted file as the *source* of a rename to an
unrelated new file in a different folder. The deletion then no longer appears as a
standalone removed file.

This is not a guess — it is reproducible and measured below.

### Evidence 1: GitHub matches git exactly

Local `git diff -M` produces the **same** `R062` pairing that GitHub's REST API
reports (`IPatientMapper.cs` renamed from `SmallHeaderPatientInfoProfile.cs`), so
GitHub is applying git's rename detection rather than anything custom:

```
$ git diff -M --name-status HEAD~1..HEAD | grep SmallHeader
R062  .../PatientHeader/SmallHeaderPatientInfoProfile.cs → .../Shared/IPatientMapper.cs
```

### Evidence 2: The similarity comes from boilerplate, not code

The two paired files were diffed in isolation, once as-is and once with the license
header/footer stripped (leaving only the `using`/`namespace`/type body):

| Variant | Git rename similarity | Result |
|---------|----------------------|--------|
| Full files (with boilerplate) | **62%** (`R062`) | Detected as a rename — deletion hidden |
| Code only (boilerplate stripped) | **2%** (`R002`) | Below threshold — shown as separate Add + Delete |

Removing the shared boilerplate drops the similarity from 62% to 2% — i.e. ~60 of
the 62 percentage points are contributed by the boilerplate alone.

### Evidence 3: Line-level breakdown

Comparing the two files line by line:

| File | Total lines | License boilerplate | Code |
|------|------------:|--------------------:|-----:|
| `SmallHeaderPatientInfoProfile.cs` (deleted) | 41 | 21 | 17 |
| `IPatientMapper.cs` (added) | 45 | 22 | 18 |

- **20 lines are byte-identical boilerplate** shared between the two files.
- Only **2** "code" lines are shared — and they are just the opening braces `{`
  and `    {`. The actual logic (an AutoMapper `Profile` class vs. an `interface`
  with a `Map` method) has **zero** meaningful overlap.

### Conclusion

The deletion of `SmallHeaderPatientInfoProfile.cs` is masked because git's rename
detection mistakes ~20 lines of repeated legal boilerplate for evidence that the
file "became" an unrelated interface in another directory. Any commit that, in the
same change, deletes one boilerplate-heavy file and adds another can trigger this —
the two files need share no real code at all.

> Note: the deleted path is not literally erased from the API — it survives only as
> the `previous_filename` of the (incorrect) rename target. But it has no standalone
> `removed` entry, and it is attributed to an unrelated file in a different folder,
> so a reader cannot tell the file was actually deleted.