# Zero-Disruption Repository Cleanup

**No master commit SHA changes. No developer coordination. No migration.**

> **Updated after live experiment.** We initially estimated large savings based on a
> local pack that was inflated by ~347 MB of locally-orphaned objects from git
> experiments — objects that were never on GitHub. A fresh bare clone from
> `github.com/stackrox/stackrox` measured the real baseline at **275 MiB**.
> The numbers below reflect that ground truth.

---

## Honest assessment

`stackrox/stackrox` at 275 MiB is a reasonably well-maintained repo for its age and
activity level. The cleanup available without rewriting history is modest in MB terms:

| Action | Pack savings | Value |
|---|---|---|
| Delete 3 binary branches | ~16 MB (6%) | Removes accidentally committed binaries |
| Delete branches >6 months old | ~11 MB (4%) | Reduces ref count by 63% |
| **Total, no SHA changes** | **~27 MB (10%)** | **Main value: ref advertisement speed** |

The **ref count reduction** is where the real performance benefit lives, not the MB
savings. Every `git fetch`, `git pull`, and clone pays a ref advertisement cost — git
transmits all ref names before negotiating what objects to send. 4,958 → 1,867 refs
means every routine git network operation is 63% lighter.

A full history rewrite (the Splunk artifacts on master) adds another ~19 MB (7%) for
a total of 17% reduction — but requires all contributors to resync and all CI/tooling
SHAs to be updated. At 46 MB of total savings on a 275 MiB repo, the disruption cost
outweighs the benefit.

---

## How git cleanup works

Git never lets you delete an object (blob, commit, tree) directly. You can only delete
**refs** (branch names, tags). Once a ref is deleted, any objects that were *only*
reachable through that ref become unreachable. `git gc` then sweeps up unreachable
objects and removes them from the pack. The sequence is always:

> **Delete refs → objects become unreachable → gc removes them from the pack**

**PR ref note (experimentally verified):** GitHub does not preserve binary objects via
closed PR refs. When a new pack is pushed that omits an object, GitHub removes it from
its object store even if a closed PR referenced it. A history rewrite on
`stackrox/stackrox` would cleanly remove binary blobs including those from historical
PRs.

---

## Action 1 — Delete 3 branches containing committed binary artifacts (~16 MB)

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

No force push. No history rewrite. Standard branch deletion.

---

## Action 2 — Delete all branches older than 6 months (~11 MB + 63% faster fetches)

3,091 of the repo's 4,958 branches were last touched before November 2025. A
comprehensive scan confirmed these branches contain **zero unique blob content** — every
source file they touch also exists on master (squash-merge workflow means content lands
on master; branch commits become orphaned metadata). What's unique to them is only
commit and tree objects — small individually but significant in aggregate.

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

**This requires a team policy and communication** — deleting other contributors'
branches without notice is disruptive. The recommended approach:

1. Announce a 2-week grace period: "branches untouched since November 2025 will be
   deleted; push a new commit to keep yours"
2. Delete in bulk after the grace period
3. Adopt a standing policy: branches merged or untouched for >6 months are deleted

---

## Action 3 — Prevent future binary commits

The binary branches were the result of compiled artifacts being accidentally committed.
A `.gitignore` addition and pre-commit hook prevent recurrence:

```gitignore
# Compiled binaries — use CI artifact storage or release downloads
tools/generate-schema/generate-schema
tools/retest/retest
qa-tests-backend/test-cluster-artifacts/roxctl-*
qa-tests-backend/test-cluster-artifacts/*.tgz
*_diagnostic_*.zip
*_diagnostic_*.tar.gz
```

Pre-commit hook to block large files:
```bash
# .git/hooks/pre-commit
MAX_SIZE=10485760  # 10 MB — matches GitHub's recommended threshold
git diff --cached --name-only | while read f; do
  size=$(git cat-file -s ":$f" 2>/dev/null || echo 0)
  if [ "$size" -gt "$MAX_SIZE" ]; then
    echo "ERROR: $f is $(( size / 1048576 )) MB — files over 10 MB should use Git LFS"
    exit 1
  fi
done
```

---

## Verification

After branch deletions and GitHub gc (allow a few days):

```bash
# Pack size
git count-objects -vH | grep size-pack

# Ref count
git ls-remote --heads origin | wc -l
```

---

## What this does not fix

~27 MB of Splunk test plugin artifacts (`.spl` files) were committed directly to master
between 2021 and 2026, then deleted from master in April 2026. Removing them from
history requires a full history rewrite and changes all master commit SHAs — adding
~7% more reduction on top of the ~10% from branch cleanup. At 46 MB total savings on
a 275 MiB repo, the disruption cost of that rewrite is hard to justify.

For full details on the analysis methodology, see [[Cleanup Details]].
