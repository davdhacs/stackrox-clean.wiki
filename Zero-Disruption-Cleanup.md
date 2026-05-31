# Zero-Disruption Repository Cleanup

**No master commit SHA changes. No developer coordination. No migration.**

The `stackrox/stackrox` repository pack has grown to ~617 MB. The majority of that
bloat can be eliminated through branch deletions and GitHub's automatic garbage
collection. This document describes the mechanism, the metrics, and exactly what to do.

---

## How git cleanup works

Git never lets you delete an object (blob, commit, tree) directly. You can only delete
**refs** (branch names, tags). Once a ref is deleted, any objects that were *only*
reachable through that ref become unreachable. `git gc` then sweeps up unreachable
objects and removes them from the pack. The sequence is always:

> **Delete refs → objects become unreachable → gc removes them from the pack**

There are three independent cleanup actions below, each with different mechanics and
different payoffs.

---

## Action 1 — Delete 3 branches containing committed binary artifacts (~17 MB)

Three branches on `origin` contain committed binary files (compiled executables,
diagnostic archives). Deleting these branches makes those blobs unreachable; GitHub gc
removes them from the pack.

| Branch | Binary artifact | Blob size | Last commit |
|---|---|---|---|
| `davdhacs/experiment-busybox-cache` | `tools/retest/retest` compiled binary | ~9 MB | Apr 2026 |
| `schema-generator` | `tools/generate-schema/generate-schema` (3 versions, in history) | ~8 MB | Sep 2025 |
| `sb/add-first-control-api` | `stackrox_diagnostic_2024_05_17_12_41_45.zip` (in history) | ~0.7 MB | May 2024 |

No open PRs. No active work. `schema-generator` and `sb/add-first-control-api` belong
to other contributors — a brief check before deleting is courteous.

**Commands:**
```bash
git push origin --delete davdhacs/experiment-busybox-cache
git push origin --delete schema-generator
git push origin --delete sb/add-first-control-api
```

**Buys: ~17 MB freed from the pack after GitHub gc**

---

## Action 2 — Delete all branches older than 6 months (~11 MB + 63% faster fetches)

3,091 of the repo's 4,958 branches were last touched before November 2025. A
comprehensive scan confirmed these branches contain **zero unique blob content** — every
source file they touch also exists on master, because the project uses squash-merge
(content lands on master; branch commits become orphaned metadata). What's unique to
them is only commit objects and tree objects — small individually, but significant in
aggregate.

| Metric | Value |
|---|---|
| Branches to delete | 3,091 |
| Unique commits freed | 24,782 |
| Unique trees freed | 22,195 |
| Unique blobs freed | 0 |
| Pack reduction | ~11 MB |

The larger gain is **ref count reduction**. Every `git fetch`, `git pull`, and clone
pays a [ref advertisement](https://git-scm.com/docs/gitprotocol-pack) cost — git must
transmit all ref names before negotiating what objects to send.

| | Before | After |
|---|---|---|
| Total refs | 4,958 | ~1,867 |
| Ref advertisement per operation | ~392 KB | ~147 KB |
| **Savings per fetch/pull/clone** | | **~245 KB (63%)** |

For a team running hundreds of CI jobs per day, this compounds: every shallow clone,
every `git fetch` in a dev's terminal, every pull in a CI runner pays this cost.

**This requires a team policy and communication** — deleting other contributors' branches
without notice is disruptive. The recommended approach:

1. Announce a 2-week grace period: "branches untouched since November 2025 will be
   deleted; push a new commit to keep yours"
2. Delete in bulk after the grace period
3. Adopt a standing policy: branches merged or untouched for >6 months are deleted

**Buys: ~11 MB freed + 63% reduction in fetch/pull/clone handshake overhead**

---

## Action 3 — GitHub gc collects orphaned blobs (~258 MB, automatic)

The pack already contains ~258 MB of **orphaned blobs** — objects unreachable from
every ref right now. No branch deletion is needed; they are already garbage. They
accumulated from prior rebases, force-pushes, and abandoned branch work over the years.

[GitHub automatically runs gc](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
on repositories periodically. The schedule is not published, but objects are typically
collected within days to weeks. You can contact GitHub support to request an expedited
gc if the timeline matters.

**Buys: ~258 MB freed, no action required**

---

## Combined summary

| Action | Pack freed | Ref reduction | Effort |
|---|---|---|---|
| Delete 3 binary branches | ~17 MB | −3 | 3 commands |
| Delete branches >6 months | ~11 MB | −3,091 | Team policy + bulk delete |
| GitHub gc (automatic) | ~258 MB | — | None |
| **Total** | **~286 MB (~46%)** | **−3,094 (63%)** | |

No master commit SHAs change. No developer coordination required beyond the branch
deletion announcement. Existing clones, CI runs, JIRA links, and chat references all
remain valid.

---

## Verification

After GitHub gc has run (allow a few days after branch deletions):

```bash
# From any fresh clone
git count-objects -vH | grep size-pack

# Confirm ref count dropped
git ls-remote --heads origin | wc -l
```

---

## What this does not fix

~27 MB of Splunk test plugin artifacts (`.spl` files) were committed directly to master
between 2021 and 2026, then deleted from master in April 2026. Removing them from
history requires a full history rewrite and changes all master commit SHAs. That is a
separate, more disruptive operation — see [[Cleanup Details]] for the full analysis.
