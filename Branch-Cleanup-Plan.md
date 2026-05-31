# Branch Cleanup Plan

This page covers the branch hygiene opportunity for `stackrox/stackrox`:
inventory methodology, performance benchmarks, and a recommended action plan.

---

## Branch inventory

A full inventory CSV of all 5,003 remote branches is maintained locally at
`~/dev/stack/stackrox-branch-inventory.csv`. Columns:

| Column | Description |
|---|---|
| `branch` | Branch name (without `origin/` prefix) |
| `last_commit_date` | ISO date of last commit on the branch |
| `age_days` | Days since last commit (as of inventory date) |
| `committer_name` | Name of the last committer |
| `committer_email` | Email of the last committer |
| `subject` | Last commit message subject |
| `category` | `release`, `release-backport`, `feature-rox`, `personal`, `konflux`, `worktree`, or `other` |

**To regenerate** (update the inventory):
```bash
NOW=$(date +%s)
git fetch --prune
git for-each-ref \
  --format="%(refname:short)|%(committerdate:unix)|%(committerdate:short)|%(committername)|%(committeremail)|%(subject)" \
  --sort=-committerdate \
  refs/remotes/origin/ | grep -v HEAD | \
awk -v now="$NOW" -F'|' 'BEGIN{
  print "branch,last_commit_date,age_days,committer_name,committer_email,subject,category"
}{
  branch = substr($1, 8)
  age = int((now - $2) / 86400)
  if (branch ~ /^release-[0-9]/) cat = "release"
  else if (branch ~ /^[0-9]+\.[0-9]+\./) cat = "release-backport"
  else if (branch ~ /^[Rr][Oo][Xx]-[0-9]+/) cat = "feature-rox"
  else if (branch ~ /^konflux\//) cat = "konflux"
  else if (branch ~ /^[a-z]+\//) cat = "personal"
  else if (branch ~ /^worktree-/) cat = "worktree"
  else cat = "other"
  gsub(/"/, "", $4); gsub(/,/, ";", $4)
  gsub(/"/, "", $5); gsub(/,/, ";", $5)
  gsub(/"/, "", $6); gsub(/,/, ";", $6)
  printf "\"%s\",\"%s\",\"%s\",\"%s\",\"%s\",\"%s\",\"%s\"\n",
    branch, $3, age, $4, $5, $6, cat
}' > stackrox-branch-inventory.csv
```

---

## Inventory snapshot (2026-05-30)

| Metric | Count |
|---|---|
| Total branches | 5,003 |
| Older than 6 months (>180 days) | 3,093 |
| Older than 1 year (>365 days) | 1,870 |
| Average age (days) | 450 |
| Oldest branch | `release/3.0.50.x` — 2,047 days (Oct 2020) |

**By category:**

| Category | Count | Notes |
|---|---|---|
| `personal` | 2,999 | Committer-prefixed branches (`davdhacs/`, `sb/`, `jv/`, etc.) |
| `other` | 1,447 | Unclassified |
| `feature-rox` | 462 | `ROX-XXXXX-description` pattern |
| `konflux` | 51 | Konflux automation branches |
| `release` | 30 | `release-X.Y` branches |
| `worktree` | 12 | Local git worktree branches |
| `release-backport` | 2 | Version-prefixed backport branches |

**Safe to delete immediately (no active work):**

| Branch | Reason |
|---|---|
| `sb/*` (45 branches) | Contributor left 2+ years ago; all branches >180 days old |
| `davdhacs/*` older than 6 months (13 branches) | Owner's own stale branches |
| `davdhacs/experiment-busybox-cache` | Contains committed binary (`tools/retest/retest`) |

---

## Performance benchmarks

Measured 2026-05-30 against `stackrox/stackrox` (current) vs `davdhacs/stackrox-clean`
(filter-repo rewritten, no PR refs).

> **Note:** This comparison is not fully apples-to-apples — `stackrox-clean` has no
> PR refs (GitHub doesn't allow pushing to `refs/pull/*`), while `stackrox/stackrox`
> has ~19,000 PR refs from its full PR history. The benchmarks show the theoretical
> maximum improvement from eliminating all stale refs, not just branch cleanup.

### Actual ref counts

| Repo | Total refs | Branch refs only |
|---|---|---|
| `stackrox/stackrox` | **24,007** | ~4,958 |
| `davdhacs/stackrox-clean` | 3,146 | ~2,093 |

The 24,007 includes `refs/pull/NNNN/head` and `refs/pull/NNNN/merge` for every PR
ever opened — roughly 19,000 PR refs that cannot be deleted.

### `git ls-remote` (5 runs, warm average — measures pure ref advertisement cost)

| Repo | Run 1 | Run 2 | Run 3 | Run 4 | Run 5 | Warm avg |
|---|---|---|---|---|---|---|
| `stackrox/stackrox` | 4.99s | 1.71s | 1.64s | 2.31s | 1.95s | **1.90s** |
| `stackrox-clean` | 1.25s | 1.26s | 1.44s | 1.20s | 1.22s | **1.27s** |
| **Improvement** | | | | | | **33% faster** |

### `git clone --depth=1` (3 runs — what CI uses)

| Repo | Run 1 | Run 2 | Run 3 | Avg |
|---|---|---|---|---|
| `stackrox/stackrox` | 8.37s | 7.93s | 7.36s | **7.88s** |
| `stackrox-clean` | 7.94s | 7.66s | 7.18s | **7.59s** |
| **Improvement** | | | | **4% faster** |

### Interpretation

**`git ls-remote` / fetch:** 33% faster with a repo that has ~8x fewer refs. This is
the ref advertisement overhead — the cost every `git fetch` and `git pull` pays before
negotiating objects.

**Shallow clone:** Only 4% faster. For `--depth=1` clones, most time is spent
downloading the tip commit's objects (the actual source files), not negotiating refs.
Ref count matters less here.

### Realistic improvement from branch cleanup alone

Deleting the 3,091 stale branches reduces total refs from 24,007 to ~20,916 — a 13%
reduction. The PR refs dominate and cannot be removed. Expected improvement:

| Operation | Realistic improvement from branch cleanup |
|---|---|
| `git ls-remote` / `git fetch` | ~5–10% faster |
| `git clone --depth=1` | ~1–2% faster |
| `git branch -a` (local) | Noticeably less output |

The improvement is real but modest precisely because PR refs (which accumulate
automatically with repo activity and can't be deleted) dominate the ref count.

---

## Recommended action plan

### Immediate (no approval needed for `davdhacs/*`)
1. Delete `davdhacs/experiment-busybox-cache` — contains a committed binary
2. Delete all `davdhacs/*` branches older than 6 months (13 branches)
3. Check with team: delete all `sb/*` branches (45 branches, contributor left 2+ years ago)

### With team communication
1. Announce 2-week grace period: any branch untouched since November 2025 will be deleted
2. After grace period, bulk-delete branches >6 months old using the inventory CSV

**Bulk delete command (after review):**
```bash
# Preview: list branches older than 180 days
awk -F',' 'NR>1{gsub(/"/, "", $3); if($3+0>180){gsub(/"/, "", $1); print $1}}' \
  stackrox-branch-inventory.csv | head -20

# Delete (run carefully, one prefix at a time):
awk -F',' 'NR>1{gsub(/"/, "", $3); if($3+0>180){gsub(/"/, "", $1); print $1}}' \
  stackrox-branch-inventory.csv | \
  xargs -P4 -I{} git push origin --delete {}
```

### Standing policy (propose to team)
- Branches merged or untouched for >6 months are deleted
- Automate with a monthly scheduled workflow using the inventory script above
- Add pre-commit hook to block files over 10 MB (see [[Cleanup Details]])
