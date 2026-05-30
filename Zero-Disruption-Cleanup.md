# Zero-Disruption Repository Cleanup

**No master commit SHA changes. No developer coordination. No migration.**

The `stackrox/stackrox` repository pack has grown to ~618 MB. The majority of that
bloat can be eliminated by deleting a small number of stale branches and letting
GitHub's garbage collection run. This document describes exactly what to do.

---

## What Causes the Bloat

Binary artifacts were accidentally committed to branches that were never cleaned up.
Once committed, git keeps the binary objects in the pack indefinitely — even after the
branch is no longer actively used — because they are still reachable from a ref.
Deleting the branch makes the objects unreachable, and GitHub's gc removes them on its
next run.

Separately, the repository contains orphaned objects (unreachable from any ref) that
accumulated from prior rebases and force-pushes. These are already inert but are still
carried in the pack; they are removed by the same gc pass.

---

## Expected Savings

| Source | Estimated savings |
|---|---|
| Branch binaries (deleted by this proposal) | ~16 MB |
| Orphaned blobs (auto-pruned by GitHub gc) | ~258 MB |
| **Total** | **~274 MB (~44% of current pack)** |

No master commits are touched. No SHAs change. Existing clones, CI runs, JIRA links,
and chat references remain valid.

---

## Branches to Delete

The following branches on `origin` contain committed binary artifacts and have no
ongoing work:

| Branch | Binary artifact | Size | Last commit |
|---|---|---|---|
| `schema-generator` | `tools/generate-schema/generate-schema` (3 versions) | ~11 MB | Sep 2025 |
| `davdhacs/experiment-busybox-cache` | `tools/retest/retest` | ~5 MB | Apr 2026 |
| `sb/add-first-control-api` | `stackrox_diagnostic_2024_05_17_12_41_45.zip` | ~0.7 MB | May 2024 |

These branches contain no source code changes that are not already merged to master or
available elsewhere. Each was a personal experiment or work-in-progress that was
abandoned without cleanup.

---

## Commands

Verify the branches still exist before deleting:

```bash
git fetch --prune
git branch -r | grep -E "schema-generator|experiment-busybox-cache|sb/add-first-control-api"
```

Delete them:

```bash
git push origin --delete schema-generator
git push origin --delete davdhacs/experiment-busybox-cache
git push origin --delete sb/add-first-control-api
```

No force push. No history rewrite. Standard branch deletion.

---

## How GitHub gc Works

[GitHub automatically runs garbage collection](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
on repositories periodically. Once a branch is deleted, the objects it referenced
become unreachable from all remaining refs and are eligible for pruning. GitHub does
not publish an exact schedule, but objects are typically collected within days. The
~258 MB of already-orphaned objects may be pruned sooner, as they are already
unreachable.

The pack size reduction will be visible to anyone who clones after the gc completes.
Existing clones are unaffected — their local packs already contain the objects and
nothing forces a re-clone.

---

## What This Does Not Fix

~27 MB of Splunk test plugin artifacts (`.spl` files) were committed directly to master
between 2021 and 2026, then deleted from master in April 2026 via
`e47086a472 ROX-33752`. Because they were on master, removing them from history
requires a full history rewrite and changes all master commit SHAs. That is a separate,
more disruptive operation and is not part of this proposal.

For full details on the analysis methodology and the possible further optimization, see
the [[Cleanup Details]] page.

---

## Verification

After GitHub gc has run, confirm the pack has shrunk:

```bash
# From any fresh clone
git count-objects -vH | grep size-pack
```

To check immediately after branch deletion (before gc), verify the branches are gone:

```bash
git fetch --prune
git branch -r | grep -E "schema-generator|experiment-busybox-cache|add-first-control-api"
# Should produce no output
```
