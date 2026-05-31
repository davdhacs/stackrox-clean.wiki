# Git History Cleanup — stackrox-clean

This document captures the full analysis, methodology, commands, and experimentally
verified results of the history rewrite that produced this repository from
`stackrox/stackrox`.

---

## Conclusion

After a live experiment — cloning directly from GitHub, running the cleanup, pushing
back, and measuring — the honest picture is:

- **Real GitHub baseline: 275 MiB** (not 617 MB; the local pack was inflated by
  ~347 MB of locally-orphaned objects from git experiments that were never on GitHub)
- **Without history rewrite: ~10% reduction** (~27 MB) from branch deletions
- **With history rewrite: ~17% total** (~46 MB) — experimentally confirmed
- **Main value of cleanup:** ref count (4,958 → ~1,867, 63% fewer) improves the
  speed of every `git fetch`, `git pull`, and clone handshake
- **History rewrite recommendation:** the 46 MB / 17% savings does not justify the
  coordination cost for 100 engineers. The branch cleanup alone is the practical path.

`stackrox/stackrox` at 275 MiB is a reasonably well-maintained repository for its
age and activity. The meaningful ongoing action is preventing new binary commits via
`.gitignore` and a pre-commit hook, and adopting a policy of deleting branches older
than 6 months.

---

## Background

Over time the upstream `stackrox/stackrox` repository accumulated ~618 MB of pack data,
driven by four categories of bloat:

| Category | Examples | Cause |
|---|---|---|
| Orphaned blobs | 8 unreachable objects | Unreachable from any ref — likely from prior rebases/force-pushes |
| Binaries on branches | `roxctl-central`, `generate-schema`, `retest` | Compiled artifacts accidentally committed on local branches |
| Splunk test artifacts on master | `TA-stackrox-*.spl`, `splunk-common-information-model-cim_511.tgz` | Binary test fixtures committed to master, later deleted |
| Accidental commits | `stackrox_diagnostic_2024_05_17_12_41_45.zip` | Diagnostic bundle committed on a WIP branch |

Clone cost before cleanup: **618 MB** for a bare clone with full history.

---

## Results

> **Note:** These results are from an experiment using a fresh bare clone directly from
> `github.com/stackrox/stackrox` pushed to `davdhacs/stackrox-clean`. All figures
> reflect GitHub's actual pack size — not a local pack which contained ~347 MB of
> locally-orphaned objects from prior git experiments that were never on GitHub.

| Metric | Before (GitHub baseline) | After (history rewrite) |
|---|---|---|
| Pack size | **275 MiB** | **229 MiB** |
| Reduction | — | **~46 MiB (17%)** |
| Git objects | 553,238 | 524,618 (−5%) |
| Master tip SHA | `3abcb62a72` | `69d2f4fb39` (all SHAs changed) |
| Commits | 23,013+ | 23,013+ (all history preserved) |

**Resulting pack sizes by scenario:**

| Scenario | Pack size | Reduction | SHA changes? |
|---|---|---|---|
| GitHub upstream today | 275 MiB | — | — |
| Delete binary branches only | ~259 MiB | ~6% | **No** |
| + Delete stale branches (>6 months) | ~248 MiB | ~10% | **No** |
| Full history rewrite (all of above + Splunk) | **229 MiB** ✅ measured | **17%** | Yes — all master SHAs change |

### PR ref finding

During the experiment, a PR was deliberately created and closed on a branch containing
a 9 MB binary blob (`tools/retest/retest`), then the cleaned pack was pushed. A fresh
clone confirmed the blob was **absent** — GitHub does not preserve binary objects via
closed PR refs when a new pack is pushed that omits them. This is important for the
upstream case: a history rewrite on `stackrox/stackrox` would clean up blobs even if
historical PRs referenced them.

---

## What Was Found — By SHA Impact

From the real GitHub baseline of 275 MiB, **~16 MB (35% of recoverable) requires no
master SHA changes**. The Splunk artifacts (~27 MB) in master history account for the
majority of what a history rewrite adds.

### No master SHA changes required (~16 MB)

| Item | Size | Date committed | Notes |
|---|---|---|---|
| 8 orphaned blobs | ~258 MB | Unknown | Unreachable from all refs — pruned automatically by gc once branches are deleted |
| `test-cluster-artifacts/roxctl-central` + `roxctl-secured-cluster-services` | ~29 MB | Oct 2025 | Branch `draft ocpinterop tests`, never merged to master; same binary content committed under two names |
| `tools/generate-schema/generate-schema` (3 versions) | ~11 MB | Sep 2025 | Local dev branch; binary committed during active development, cleaned up on same branch |
| `tools/retest/retest` | ~5 MB | Apr 2026 | Branch-only |
| `test-cluster-artifacts/data.tgz` | ~1 MB | Oct 2025 | Branch `draft ocpinterop tests`, never merged to master |
| `stackrox_diagnostic_2024_05_17_12_41_45.zip` | ~0.7 MB | May 2024 | Accidental commit on a WIP branch |

### Master SHA changes required (~27 MB)

These were committed directly to master and require a full history rewrite to remove.
All were deleted from master on **Apr 10, 2026** (`e47086a472 ROX-33752`).

| Item | Size | Added to master | Age when deleted |
|---|---|---|---|
| `2021-04-13-TA-stackrox-1.1.2-input-validation-patched.spl` | 4.5 MB | May 2021 | ~5 years |
| `2021-07-23-TA-stackrox-1.2.0-input-validation-patched.spl` | 4.5 MB | Aug 2021 | ~5 years |
| `2023-07-10-TA-stackrox-2.0.0.spl` | 3.8 MB | Jul 2023 | ~3 years |
| `splunk-common-information-model-cim_511.tgz` | 2.2 MB | Jul 2023 | ~3 years |
| `2024-09-17-TA-stackrox-2.0.3.spl` | 3.8 MB | Sep 2024 | ~8 months |
| `2025-01-17-TA-stackrox-2.0.4.spl` | 3.8 MB | Jan 2025 | ~4 months |
| `TA-stackrox-2.0.5.spl` | 4.6 MB | Mar 2026 | ~6 weeks |

### Summary

| Approach | Pack after | Savings | SHA impact |
|---|---|---|---|
| GitHub baseline | 275 MiB | — | — |
| Delete binary branches | ~259 MiB | ~16 MB | None |
| + Delete stale branches >6 months | ~248 MiB | ~27 MB | None |
| + Full history rewrite (Splunk from master) | **229 MiB** ✅ | **~46 MB** | All master SHAs change |

---

## Removal Criteria

Files were removed using two rules applied in order.

### Rule 1 — Categorical removal (regardless of size)

The following types of file have no place in a source repository:

- **Compiled executables** — Go binaries, platform-native executables. These belong in CI artifact storage or release downloads, not source control. Fetching from a registry at test time is always preferable to committing.
- **Third-party plugin packages** (`.spl`, `.vsix`, `.tgz` plugin bundles) — belong in a package registry or downloaded at test time.
- **Diagnostic or debug dumps** (`*_diagnostic_*.zip`, cluster state snapshots) — these are operational artifacts; committing them is always accidental.
- **Test cluster state artifacts** — `kubeconfig`, `admin-password`, compiled binaries captured from a live cluster run.

All files removed in Pass 1 (see [Reproducible Commands](#reproducible-commands)) fall into one of these categories. Size is irrelevant — a 1 KB compiled binary is just as wrong as a 100 MB one.

### Rule 2 — Size threshold safety net (10 MB)

Pass 2 uses [`--strip-blobs-bigger-than 10M`](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html#_options) as a backstop to catch anything missed by path-based removal — for example, the same binary committed under a second filename.

**Why 10 MB?** This is the threshold [recommended by GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) as the point at which files "may cause performance problems" and should be considered for [Git LFS](https://git-lfs.com/). GitHub issues a soft warning at 50 MB and rejects pushes above 100 MB. The 10 MB line is also widely used as a pre-commit hook limit in large open source repositories and internal monorepos.

This threshold is safe for this repository: the largest intentional live file is `central/testutils/testdata/imgdata.json.gz` at 9.9 MB (see [What Was Kept](#what-was-kept)). If a new legitimate file larger than 10 MB is added to master before re-running, verify the threshold is still appropriate before executing Pass 2.

---

## What Was Removed

### Binaries — branch-only (never in master's working tree)

| File | Size | Notes |
|---|---|---|
| `qa-tests-backend/test-cluster-artifacts/roxctl-central` | 29 MB | Compiled Go binary, branch `draft ocpinterop tests` |
| `qa-tests-backend/test-cluster-artifacts/roxctl-secured-cluster-services` | 29 MB | Same binary content, different name in the same commit |
| `qa-tests-backend/test-cluster-artifacts/data.tgz` | 1 MB | Test cluster tarball, same branch |
| `tools/generate-schema/generate-schema` (3 versions) | ~11 MB | Compiled Go binary checked in during schema-generator development |
| `tools/retest/retest` | ~5 MB | Compiled binary |
| `stackrox_diagnostic_2024_05_17_12_41_45.zip` | 0.7 MB | Diagnostic bundle accidentally committed on a WIP branch |

### Splunk test artifacts — were on master history, then deleted

These were committed to master via `ROX-17753`/`ROX-7634`/`ROX-6370` and later
removed by `3f9a5ebd9a Delete unused splunk TA artifacts` and
`e47086a472 ROX-33752: update Splunk TA integration test for UCC-based TA`.

| File | Size |
|---|---|
| `qa-tests-backend/artifacts/splunk-violations-test/TA-stackrox-2.0.5.spl` | 4.6 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2024-09-17-TA-stackrox-2.0.3.spl` | 3.8 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2025-01-17-TA-stackrox-2.0.4.spl` | 3.8 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2023-07-10-TA-stackrox-2.0.0.spl` | 3.8 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2021-07-23-TA-stackrox-1.2.0-input-validation-patched.spl` | 4.5 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/2021-04-13-TA-stackrox-1.1.2-input-validation-patched.spl` | 4.5 MB |
| `qa-tests-backend/artifacts/splunk-violations-test/splunk-common-information-model-cim_511.tgz` | 2.2 MB |

### Orphaned blobs (auto-dropped)

8 blobs totalling ~258 MB that were unreachable from all refs — git garbage that
[`git gc`](https://git-scm.com/docs/git-gc) cannot remove once packed. These are
dropped automatically when `filter-repo` rewrites history because it only packs objects
reachable from the rewritten refs.

---

## What Was Kept

All source code is untouched. The following binary test fixtures are live on `master`
and were intentionally left in place:

| File | Size | Purpose |
|---|---|---|
| `central/testutils/testdata/imgdata.json.gz` | 9.9 MB | Image scanning benchmark fixture (100 MB uncompressed) |
| `compliance/node/index/testdata/usr/share/rpm/rpmdb.sqlite` | 1.4 MB | RPM database snapshot for compliance node tests |
| `qa-tests-backend/artifacts/upgrade-tests/v2.4.16.4/stackrox_db_2019_03_01_03_48_45.zip` | 1.3 MB | DB snapshot from 2019 for upgrade regression tests |
| `pkg/fixtures/image/files/wordpress-centos-6.json` | 0.5 MB | Image fixture |
| `pkg/mitre/files/mitre.json` | 0.5 MB | [MITRE ATT&CK](https://attack.mitre.org/) dataset |

> **Follow-up candidate:** `stackrox_db_2019_03_01_03_48_45.zip` was added in a single
> commit in 2019 (`c0718a6dbe`) and has no code references in the current tree. If the
> v2.4.16 upgrade path is no longer tested, this file can be deleted from master via a
> normal commit (no history rewrite needed) and the next sync of this repo would shrink
> by another ~1.3 MB.

---

## Reproducible Commands

The following sequence reproduces the full cleanup from any clone of
`stackrox/stackrox`. Requires [`git-filter-repo`](https://github.com/newren/git-filter-repo)
(`pip install git-filter-repo` or `brew install git-filter-repo`).

### Step 1 — Audit large blobs

[`git filter-repo --analyze`](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html#_analysis) produces a full report of blobs sorted by size, with paths, in seconds:

```bash
git filter-repo --analyze
# Report written to .git/filter-repo/analysis/
# Key file: .git/filter-repo/analysis/blob-shas-and-paths.txt
```

For ad-hoc queries:

```bash
# List all blob objects over 500 KB, sorted by compressed disk size
git cat-file --batch-all-objects --batch-check='%(objectsize:disk) %(objecttype) %(objectname)' \
  | awk '$2=="blob" && $1>500000 {print}' \
  | sort -rn

# Check whether a commit is on master (branch-only = safe to rewrite)
git merge-base --is-ancestor <sha> master && echo "on master" || echo "branch-only"
```

### Step 2 — Create a clean bare clone to experiment on

Never run `filter-repo` on your working checkout. Clone first:

```bash
git clone --bare /path/to/stackrox /tmp/stackrox-clean.git
cd /tmp/stackrox-clean.git
```

### Step 3 — Strip binary artifacts

**Pass 1:** remove specific paths from all commits across all refs.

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

**Pass 2:** size-based safety net. Catches the same binary committed under multiple
filenames (in this repo: `roxctl-central` and `roxctl-secured-cluster-services` were
byte-for-byte identical — removing one path left the blob alive via the other).

```bash
git filter-repo --strip-blobs-bigger-than 10M --force
```

Before re-running against a future state of the repo, confirm that the largest
intentional file on master is still under 10 MB:

```bash
git ls-tree -r master | awk '{print $3}' | \
  git cat-file --batch-check='%(objectsize:disk) %(objectname)' | \
  sort -rn | head -5
```

### Step 4 — Prune unreachable objects

```bash
git gc --prune=now
```

This removes any remaining unreachable objects and consolidates loose objects into a
pack. No special compression flags are needed: once pushed to GitHub, their
infrastructure repacks the objects with their own settings — your local delta
compression is not preserved through a clone.

### Step 5 — Verify

```bash
# Confirm removed files are gone from HEAD
git cat-file -t "HEAD:qa-tests-backend/test-cluster-artifacts/roxctl-central" 2>/dev/null \
  || echo "GONE: roxctl-central"

# Confirm live fixtures are intact
git cat-file -t "HEAD:central/testutils/testdata/imgdata.json.gz" \
  && echo "OK: imgdata.json.gz"

# Confirm no blobs over 10 MB remain
result=$(git cat-file --batch-all-objects --batch-check='%(objectsize:disk) %(objecttype) %(objectname)' \
  | awk '$2=="blob" && $1>10000000 {print}')
[ -z "$result" ] && echo "OK: no blobs over 10 MB" || echo "FOUND LARGE BLOBS: $result"

# Final pack size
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

### The SHA constraint

Git commit SHAs are a cryptographic chain — each commit's SHA includes its parent's
SHA. If any ancestor commit changes (because a blob is removed from it), every
downstream commit gets a new SHA too. This is not a `filter-repo` limitation; it is
fundamental to git's integrity model. No tool can remove content from an ancestor
commit while preserving a descendant's SHA.

### What can be done with zero SHA changes (recommended first step)

The majority of the bloat does not require touching master history at all:

| Action | How | Savings | SHA impact |
|---|---|---|---|
| Delete the ~5 problem branches from `origin` | `git push origin --delete <branch>` | ~46 MB | None |
| Orphaned blobs pruned by GitHub gc | Automatic once branches are deleted and blobs become unreachable | ~258 MB | None |

Total: **~300 MB recoverable with branch deletions alone** — no dev coordination, no CI
updates, no migration.

The branches to delete are the ones that introduced the binary artifacts listed in
[What Was Removed](#what-was-removed): `draft ocpinterop tests` and the local branches
containing `tools/generate-schema/generate-schema` and `tools/retest/retest`.

### Possible further optimization: full history rewrite

The remaining bloat (~27 MB of Splunk artifacts) is embedded in master history —
added ~2 years ago, deleted ~4 months ago by
`e47086a472 ROX-33752: update Splunk TA integration test for UCC-based TA`. Removing
them requires rewriting master history, which changes all commit SHAs.

If pursued, applying this to `stackrox/stackrox` would require:

- A coordinated force-push to `master` and all affected branches
- Every contributor running `git fetch && git reset --hard origin/master`
- CI systems, bots, and tooling that store commit SHAs (e.g. JIRA links, Prow job
  references) referencing invalid SHAs after the rewrite

For each developer the mechanical cost is one command. The coordination cost is a
planned announcement and a maintenance window.

**Refs are pruned.** `filter-repo` drops branches where all commits became empty after
path removal. The original ~7,000 refs collapsed to ~2,000. The pruned refs were
remote-tracking branches from contributors whose branches contained only the removed
artifacts — no active work was lost.

**Orphaned blobs are a one-time fix.** Once stripped, they cannot re-accumulate
naturally. New orphans would only appear from future history rewrites or abandoned
force-pushed branches.

### Considered alternatives

**Server-side shallow history.** Pushing a shallow clone to GitHub as the new upstream
would preserve recent commit SHAs and remove old bloat, but permanently destroys git
history — `git blame`, `git bisect`, and `git log` hit a hard wall at the truncation
point. Not recommended.

**Optimized mirror repo.** Maintaining a cleaned mirror alongside `stackrox/stackrox`
and letting developers or CI opt in was considered. The mirror approach avoids any
forced migration but introduces two problems: a continuous sync job to keep the mirror
current, and two populations of clones with different commit SHAs for the same
codebase. The SHA divergence between mirror and original would cause confusion and
errors on branches that cross between them. Not recommended.

---

## Preventing Future Bloat

### .gitignore

```gitignore
# Compiled binaries — fetch from CI artifact storage or release downloads instead
tools/generate-schema/generate-schema
tools/retest/retest
qa-tests-backend/test-cluster-artifacts/roxctl-*

# Diagnostic and cluster state dumps
*_diagnostic_*.zip
*_diagnostic_*.tar.gz
qa-tests-backend/test-cluster-artifacts/*.tgz
```

### Git LFS for large test fixtures

For binary test fixtures that genuinely belong in the repo and are over a few MB,
[Git LFS](https://git-lfs.com/) stores the content externally while keeping a small
pointer file in the pack. Clone cost stays low regardless of fixture size:

```bash
git lfs track "*.sqlite"
git lfs track "**/*.json.gz"
```

[GitHub's Git LFS documentation](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage) covers setup and pricing (free up to 1 GB storage / 1 GB bandwidth per month).

### Pre-commit hook

To prevent accidental binary commits before they enter history:

```bash
# .git/hooks/pre-commit (or via pre-commit framework)
MAX_SIZE=10485760  # 10 MB
git diff --cached --name-only | while read f; do
  size=$(git cat-file -s ":$f" 2>/dev/null || echo 0)
  if [ "$size" -gt "$MAX_SIZE" ]; then
    echo "ERROR: $f is $(( size / 1048576 )) MB — files over 10 MB should use Git LFS"
    exit 1
  fi
done
```

---

## Tooling

- [`git-filter-repo`](https://github.com/newren/git-filter-repo) — the modern replacement for `git filter-branch` and [BFG Repo Cleaner](https://rtyley.github.io/bfg-repo-cleaner/). Single-pass Python script, significantly faster, safer defaults (no `refs/original/` backup clutter, explicit `--force` required).
- [`git gc`](https://git-scm.com/docs/git-gc) — prunes unreachable objects and consolidates loose objects. Standard settings are appropriate for an active development repo; GitHub repacks with its own settings on the server side regardless of local flags.
- [GitHub: About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) — GitHub's official guidance on file size limits and Git LFS.
- [Git LFS](https://git-lfs.com/) — open source Git extension for versioning large files outside the pack.
