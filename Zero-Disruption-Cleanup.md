# Zero-Disruption Repository Cleanup

**No master commit SHA changes. No developer coordination. No migration.**

The `stackrox/stackrox` repository pack has grown to ~618 MB. The majority of that
bloat can be eliminated by deleting a small number of stale branches and letting
GitHub's garbage collection run. This document describes exactly what to do.

---

## What Causes the Bloat

There are two independent sources of bloat, each cleaned up differently.

### 1. Orphaned objects (~258 MB) — the main event

The repository pack contains ~258 MB of objects that are already unreachable from every
ref. These accumulated from prior rebases, force-pushes, and abandoned branches over
the years. Git cannot remove packed orphaned objects with a normal `git gc` once they
are in a pack file — it requires a push to a fresh remote (which is how
`stackrox-clean` was produced) or GitHub running gc with `--prune=now`.

**No action required to make these eligible for collection — they already are.**
GitHub runs gc on repositories periodically. The ~258 MB will be pruned on GitHub's
next gc pass for this repo. The schedule is not published, but it typically happens
within days to weeks of objects becoming unreachable. You can contact GitHub support to
request an expedited gc if needed.

### 2. Branch binaries (~17 MB) — stale branches with committed artifacts

Three branches on `origin` contain committed binary artifacts and have no ongoing work.
Deleting them makes their objects unreachable, which puts them in the same category as
the orphaned blobs above — eligible for GitHub gc.

---

## Expected Savings

| Source | Estimated savings | Action required |
|---|---|---|
| Orphaned blobs | ~258 MB | None — GitHub gc handles automatically |
| Branch binaries | ~17 MB | Delete 3 branches |
| **Total** | **~275 MB (~44% of current pack)** | |

No master commits are touched. No SHAs change. Existing clones, CI runs, JIRA links,
and chat references remain valid.

---

## Branches to Delete

The following branches on `origin` contain committed binary artifacts and have no
ongoing work or open PRs:

| Branch | Binary artifact | Size | Last commit |
|---|---|---|---|
| `davdhacs/experiment-busybox-cache` | `tools/retest/retest` | ~5 MB | Apr 2026 |
| `schema-generator` | `tools/generate-schema/generate-schema` (3 versions) | ~11 MB | Sep 2025 |
| `sb/add-first-control-api` | `stackrox_diagnostic_2024_05_17_12_41_45.zip` | ~0.7 MB | May 2024 |

`schema-generator` and `sb/add-first-control-api` belong to other contributors — a
brief check with their owners before deleting is courteous, though both branches are
clearly abandoned (no open PRs, last touched 8–20 months ago).

---

## Commands

Verify the branches still exist before deleting:

```bash
git fetch --prune
git branch -r | grep -E "schema-generator|experiment-busybox-cache|sb/add-first-control-api"
```

Delete them:

```bash
git push origin --delete davdhacs/experiment-busybox-cache
git push origin --delete schema-generator
git push origin --delete sb/add-first-control-api
```

No force push. No history rewrite. Standard branch deletion.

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
