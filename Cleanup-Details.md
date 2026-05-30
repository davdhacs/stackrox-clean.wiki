# Git History Cleanup — stackrox-clean

This document captures the full analysis, methodology, commands, and results of the
history rewrite that produced this repository from `stackrox/stackrox`.

---

## Background

Over time the upstream `stackrox/stackrox` repository accumulated ~618 MB of pack data,
driven by four categories of bloat:

| Category | Examples | Cause |
|---|---|---|
| Orphaned blobs | 8 mystery blobs | Unreachable from any ref — likely from prior rebases/force-pushes |
| Binaries on branches | `roxctl-central`, `generate-schema`, `retest` | Compiled artifacts accidentally committed on local branches |
| Splunk test artifacts on master | `TA-stackrox-*.spl`, `splunk-common-information-model-cim_511.tgz` | Binary test fixtures committed to master, later deleted |
| Accidental commits | `stackrox_diagnostic_2024_05_17_12_41_45.zip` | Diagnostic bundle committed on a branch |

Clone cost before cleanup: **618 MB** for a bare clone with full history.

---

## Results

| Metric | Before | After |
|---|---|---|
| Pack size | 617.6 MiB | 102.3 MiB |
| Reduction | — | **83%** |
| Git objects | 738,871 | 466,353 (−37%) |
| Refs | 7,057 | 2,093 |
| Commits | 23,013 | 23,013 (all history preserved) |

The 83% reduction comes from three sources:
- ~258 MB of orphaned/unreachable blobs (auto-dropped by filter-repo)
- ~77 MB of committed binary artifacts stripped from history
- ~178 MB recovered via `git gc --aggressive` delta-compression on the now-smaller object graph

---

## What Was Removed

### Binaries — branch-only (never in master's working tree)

| File | Approx size | Notes |
|---|---|---|
| `qa-tests-backend/test-cluster-artifacts/roxctl-central` | 29 MB | Compiled Go binary, branch `draft ocpinterop tests` |
| `qa-tests-backend/test-cluster-artifacts/roxctl-secured-cluster-services` | 29 MB | Same binary content as above, different name, same commit |
| `qa-tests-backend/test-cluster-artifacts/data.tgz` | 1 MB | Test cluster tarball, same branch |
| `tools/generate-schema/generate-schema` (3 versions) | ~11 MB | Compiled Go binary checked in during schema-generator development |
| `tools/retest/retest` | ~5 MB | Compiled binary |
| `stackrox_diagnostic_2024_05_17_12_41_45.zip` | 0.7 MB | Diagnostic bundle accidentally committed on a WIP branch |

### Splunk test artifacts — were on master history, then deleted

These were committed to master via `ROX-17753`/`ROX-7634`/`ROX-6370` and later
removed by `3f9a5ebd9a Delete unused splunk TA artifacts` and
`e47086a472 ROX-33752: update Splunk TA integration test for UCC-based TA`.

| File | Approx size |
|---|---|
| `qa-tests-backend/artifacts/splunk-violations-test/TA-stackrox-2.0.5.spl` | 4.6 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2024-09-17-TA-stackrox-2.0.3.spl` | 3.8 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2025-01-17-TA-stackrox-2.0.4.spl` | 3.8 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2023-07-10-TA-stackrox-2.0.0.spl` | 3.8 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2021-07-23-TA-stackrox-1.2.0-input-validation-patched.spl` | 4.5 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2021-04-13-TA-stackrox-1.1.2-input-validation-patched.spl` | 4.5 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/splunk-common-information-model-cim_511.tgz` | 2.2 MB |

### Orphaned blobs (auto-dropped)

8 blobs totalling ~258 MB that were unreachable from all refs — git garbage that a
normal `git gc` cannot remove once objects are packed. These are dropped automatically
when `filter-repo` rewrites history because it only packs objects reachable from the
rewritten refs.

---

## What Was Kept

All source code is untouched. The following large binary test fixtures are still present
because they are live on `master` and intentional:

| File | Size | Purpose |
|---|---|---|
| `central/testutils/testdata/imgdata.json.gz` | 9.9 MB | Image scanning test fixture |
| `compliance/node/index/testdata/usr/share/rpm/rpmdb.sqlite` | 1.4 MB | RPM database for compliance node tests |
| `qa-tests-backend/artifacts/upgrade-tests/v2.4.16.4/stackrox_db_2019_03_01_03_48_45.zip` | 1.3 MB | Legacy DB snapshot for upgrade regression tests |
| `pkg/fixtures/image/files/wordpress-centos-6.json` | 0.5 MB | Image fixture |
| `pkg/mitre/files/mitre.json` | 0.5 MB | MITRE ATT&CK dataset |

---

## Reproducible Commands

The following sequence reproduces the full cleanup from any clone of
`stackrox/stackrox`. Requires [`git-filter-repo`](https://github.com/newren/git-filter-repo).

### Step 1 — Audit large blobs

```bash
# List all blob objects over 500 KB, sorted by disk size
git cat-file --batch-all-objects --batch-check='%(objectsize:disk) %(objecttype) %(objectname)' \
  | awk '$2=="blob" && $1>500000 {print}' \
  | sort -rn

# Map blob hashes to file paths across all history
git rev-list --all --objects \
  | awk 'NF>1' \
  | sort -k1 > /tmp/all-objects-with-paths.txt

# Find orphaned blobs (unreachable from any ref)
git cat-file --batch-all-objects --batch-check='%(objectsize:disk) %(objecttype) %(objectname)' \
  | awk '$2=="blob" && $1>500000 {print $3}' \
  | while read hash; do
      git rev-list --all --objects 2>/dev/null | grep -q "^$hash" \
        || echo "ORPHANED: $hash"
    done

# Check whether a given commit is on master
git merge-base --is-ancestor <sha> master && echo "on master" || echo "branch-only"
```

### Step 2 — Create a clean bare clone to experiment on

```bash
git clone --bare /path/to/stackrox /tmp/stackrox-clean.git
cd /tmp/stackrox-clean.git
```

### Step 3 — Strip known binary artifacts

Pass 1: remove specific paths from all commits across all refs.

```bash
git filter-repo \
  --invert-paths \
  --path "qa-tests-backend/test-cluster-artifacts/roxctl-central" \
  --path "qa-tests-backend/test-cluster-artifacts/data.tgz" \
  --path "tools/generate-schema/generate-schema" \
  --path "tools/retest/retest" \
  --path "stackrox_diagnostic_2024_05_17_12_41_45.zip" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/TA-stackrox-2.0.5.spl" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/2021-07-23-TA-stackrox-1.2.0-input-validation-patched.spl" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/2021-04-13-TA-stackrox-1.1.2-input-validation-patched.spl" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/2025-01-17-TA-stackrox-2.0.4.spl" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/2023-07-10-TA-stackrox-2.0.0.spl" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/2024-09-17-TA-stackrox-2.0.3.spl" \
  --path "qa-tests-backend/artifacts/splunk-violations-test/splunk-common-information-model-cim_511.tgz" \
  --force
```

Pass 2: safety net — strip any remaining blob over 10 MB. This catches blobs committed
under multiple filenames (the `roxctl-secured-cluster-services` case: same binary content
as `roxctl-central`, different path, same hash — Pass 1 removed one path but the object
survived via the other). The 10 MB threshold is safe because the largest intentional
live file is `imgdata.json.gz` at 9.9 MB.

```bash
git filter-repo --strip-blobs-bigger-than 10M --force
```

### Step 4 — Maximize compression

```bash
git gc --aggressive --prune=now
```

### Step 5 — Verify

```bash
# Confirm removed files are gone from HEAD
git cat-file -t "HEAD:qa-tests-backend/test-cluster-artifacts/roxctl-central" 2>/dev/null \
  || echo "GONE"

# Confirm live fixtures are intact
git cat-file -t "HEAD:central/testutils/testdata/imgdata.json.gz"

# Check no blobs over 10 MB remain
git cat-file --batch-all-objects --batch-check='%(objectsize:disk) %(objecttype) %(objectname)' \
  | awk '$2=="blob" && $1>10000000 {print}'
# (should produce no output)

# Final size
git count-objects -vH | grep size-pack
```

### Step 6 — Push to a fresh remote

```bash
git remote set-url origin git@github.com:<org>/<repo>.git
git push origin --all
git push origin --tags
```

---

## Trade-offs and Implications

**All commit SHAs change.** `git filter-repo` rewrites every commit in the graph. Even
commits that never touched a removed file get new SHAs because parent SHAs are part of
each commit's content. Applying this to `stackrox/stackrox` upstream would require:

- A coordinated force-push to `master` and all affected branches
- Every contributor running `git fetch && git reset --hard origin/master`
- CI systems, bots, and tooling that store commit SHAs (e.g. JIRA links, Prow job
  references) would reference invalid SHAs after the rewrite

**Refs are pruned.** `filter-repo` drops branches where all commits became empty
after path removal. The original ~7,000 refs collapsed to ~2,000 in this repo, as many
remote-tracking branches from contributors contained only the removed artifacts.

**Orphaned blobs are a one-time fix.** Once stripped, they cannot re-accumulate
naturally. New orphans would only appear from future history rewrites.

**The Splunk artifacts were the main master-history cost.** Because `.spl` files were
committed to master (not just branches), removing them requires rewriting master history
— the most disruptive part of the operation. If the goal were only to clean branch
artifacts (less disruption), ~390 MB → ~350 MB is achievable with zero master SHA
changes.

---

## Preventing Future Bloat

Add the following to `.gitignore` to prevent accidental binary commits:

```gitignore
# Compiled binaries — use CI artifacts or release downloads instead
tools/*/
!tools/*/**.go
!tools/*/**.sh
!tools/*/**.mod
!tools/*/**.sum

# Diagnostic and cluster artifact dumps
*_diagnostic_*.zip
qa-tests-backend/test-cluster-artifacts/roxctl-*
qa-tests-backend/test-cluster-artifacts/*.tgz
```

For large binary test fixtures that genuinely belong in the repo, consider
[Git LFS](https://git-lfs.com/) — objects are stored externally and the pack file
contains only small pointer files, so clone cost stays low regardless of fixture size.

---

## Tooling

- [`git-filter-repo`](https://github.com/newren/git-filter-repo) — the modern
  replacement for `git filter-branch` and BFG. Single-pass Python script, significantly
  faster, safer default behavior (no backup refs, no `.git/refs/original/` clutter).
- `git gc --aggressive` — repacks with maximum delta compression (`--window=250
  --depth=250` vs the default 10/50). Takes longer but yields meaningfully smaller
  packs on repos with many similar objects.
