# Lab 01 · Advanced Git: Summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists any you missed.
- Paste REAL output from your terminal inside ```text blocks. Trim long output, but don't edit it.
- "What happened and why" must be in your own words: 2–5 sentences that explain, not describe.
-->

- **Name:** Annson Dsouza
- **ID:** 261100670032
- **Repository:** https://github.com/Annson17/cce5051-lab01-261100670032
- **Final commit:** aed80be5f6da5d967b3255451672eaf42c3a03b9  <!-- `git log -1 --format=%H` of your last commit -->
- **Git version:** git version 2.56.0

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
# Team

<<< HEAD
Lead: Ravi
||||||| e3937b5
Lead: TBD
===
Lead: Asha
>>> feature/lead
Repo: cce5051
```

**What base / ours / theirs represented here:** base was the original commit (Lead: TBD) 
before either branch made edits. ours was main (Lead: Ravi), and theirs was feature/lead (Lead: Asha), 
so Git paused because both branches modified the same line differently.

**What `git merge --abort` restored and why it was safe:** git merge --abort canceled the unfinished merge,
removed the conflict markers from team.md, and reset the repo back to my last main commit. 
It was safe because I had no uncommitted changes beforehand, so no work was lost.

## Exercise 2 · Multi-file conflicts

**The `inventory.py` conflict as Git showed it:**

```text
<<< HEAD
def total_value(items, discount_pct=0):
    """Return the total value of (price, qty) items after a percentage discount."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 - discount_pct) / 100, 2)
||||||| 4920ff2
def total_value(items):
    """Return the total value of (price, qty) items."""
    return sum(line_total(p, q) for p, q in items)
===
def total_value(items, tax_pct=0):
    """Return the total value of (price, qty) items including sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 + tax_pct) / 100, 2)
>>> feature/tax
```

**My final `total_value`:**

```python
def total_value(items, discount_pct=0, tax_pct=0):
    """Return the total value of (price, qty) items after a percentage discount and sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    discounted = subtotal * (100 - discount_pct) / 100
    return round(discounted * (100 + tax_pct) / 100, 2)
```

**Why side-picking would have been wrong for `config.ini`:** Relative to the base commit (USD and 5), main updated
 currency to INR while feature/tax updated low_stock_threshold to 3 (and currency to EUR). 
Picking ours (main) would have kept the stale threshold of 5, 
whereas picking theirs (feature/tax) would have overwritten INR with EUR, 
silently losing one team's update either way.

**`git lg` after the merge and `./scripts/check.sh ex02`:**

```text
*   881c732 (HEAD -> main) Merge branch 'feature/tax'
|\  
| * a1b1c94 (feature/tax) Add sales tax support
* | 7991d1f Add percentage discount support
|/  
* 4920ff2 Initial inventory module
== ex02 · multi-file conflicts
  [PASS] main tip is a merge of feature/tax
  [PASS] no conflict markers on main
  [PASS] no merge in progress and working tree clean
  [PASS] test_inventory.py passes
  [PASS] both test_discount and test_tax kept
  [PASS] discount AND tax both applied (100, -10%, +18% = 106.2)
  [PASS] config.ini: currency = INR (main) and threshold = 3 (tax team)
  [PASS] README keeps both the Discounts and Tax sections

Result: 8 passed, 0 failed  (git 2.56.0)
```

## Exercise 3 · Rebase with repeated conflicts

**Where the rebase stopped, and why commit B didn't:** The rebase stopped twice: at Commit A (Add period to header) and Commit C (Add page count to footer). Commit B (Add row summary) did not stop because it modified body(), which main never touched, so Git applied it cleanly.

**What *ours* / *theirs* meant at stop 1:** During a rebase, Git checks out main first and replays branch commits onto it, so ours (HEAD) was main's renamed header (Monthly Sales Report) and theirs (69aab5d) was Commit A (Add period to header).

**`git range-diff main ORIG_HEAD HEAD`:**

```text
1:  69aab5d ! 1:  36d4c9e Add period to header
    @@ report.py


     -def header():
    --    return "Monthly Report"
    +-    return "Monthly Sales Report"
     +def header(period):
    -+    return f"Monthly Report - {period}"
    ++    return f"Monthly Sales Report - {period}"


      def body(rows):
2:  b2cc98e = 2:  098b524 Add row summary
3:  8800784 < -:  ------- Add page count to footer
-:  ------- > 3:  0cace29 Add page count to footer
```

**Meaning of the `=` and `!` lines:** = (Add row summary) means the commit's patch was replayed identically onto main. ! (Add period to header, along with </> on Add page count to footer) means the patch changed because I had to resolve a conflict with main.

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | Undid 2 commits while keeping config_loader.py staged so I could combine parts 1 and 2 into one commit. |
| `--mixed` | Undid the debug commit and unstaged debug_hooks.py, leaving it in my folder so I could delete it. |
| `--hard` | Not run; using HEAD~3 at the start would have erased all 3 local commits and deleted their files permanently. |

**Why the bug fix had to be a revert:** "Introduce shouting bug" was already pushed to origin/main. Using git
 reset would have rewritten shared history and blocked a normal git push,
 whereas git revert added a new commit on top that safely undid the bug without erasing history.
**Final `git lg`:**

```text
* bfa2f1e (HEAD -> main, origin/main) Revert "Introduce shouting bug"
* cc7dd33 Add config loader
* 39ac264 Add docs
* a160696 Introduce shouting bug
* 875544b Add farewell module
* 3fa09cd Add greeting module
```

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
67e3d41 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
a0c2e25 HEAD@{1}: checkout: moving from experiment to main  <==
253625e HEAD@{2}: commit: Experiment: benchmark notes  <==
6c8876f HEAD@{3}: commit: Experiment: parallel export
a0c2e25 HEAD@{4}: checkout: moving from main to experiment
a0c2e25 HEAD@{5}: commit: Add export tests
8a9e53a HEAD@{6}: commit: Add JSON export
430033b HEAD@{7}: commit: Add CSV export
67e3d41 (HEAD -> main) HEAD@{8}: commit (initial): Initial exporter skeleton
```

**Recovery commands:**

```bash
git reset --hard HEAD@{1}
git branch experiment 253625e
```

**Why the deleted branch was still recoverable:** Deleting experiment removed the branch pointer and its branch-specific reflog, but Git keeps a separate HEAD reflog that logs every commit and checkout HEAD visited. Because HEAD was on experiment when Experiment: benchmark notes (253625e) was committed, the hash stayed in HEAD's reflog so I could recreate the branch there.

**One loss the reflog cannot recover:** Uncommitted working-tree or staged edits wiped by git reset --hard or git checkout -- <file>, since the reflog only records commits that HEAD or a branch pointed to—never uncommitted files.

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
pick d5ca5ab # Add search index
fixup 79a79bb # fix typo in index
fixup 952f825 # fixup! Add search index
reword 83ed699 # wip
fixup 5885252 # WIP debug print
fixup 89cd116 # Add query parser
fixup f268358 # Remove debug print
reword b7b02a2 # add tests
```

**Before / after `git log --oneline main..` and the tree ids:**

```text
Before:
b7b02a2 add tests
952f825 fixup! Add search index
f268358 Remove debug print
89cd116 Add query parser
5885252 WIP debug print
79a79bb fix typo in index
83ed699 wip
d5ca5ab Add search index
Tree ID before: 330c62f8a165d208f42487788cd8820ecb5a1203

After:
0ef673b (HEAD -> feature/search) Add search tests
52d173e Add query parser
892dd03 Add search index
Tree ID after: 330c62f8a165d208f42487788cd8820ecb5a1203
```

**Why equal tree ids matter:** Identical tree IDs prove that the final directory snapshot (every file's contents and permissions) is byte-for-byte unchanged—only the commit history was rewritten, confirming no code was altered or lost during the rebase.

**Part B: reflog line and command used:** 5768679 feature/export@{1}: commit: Add XML exporter
git reset --hard feature/export@{1}

**When I'd use `squash` instead of `fixup`:** Choose squash when both commits contain useful explanations or context in their commit messages that should be merged into the final commit message, and choose fixup when the follow-up commit is just a minor cleanup (like fixing a typo or removing a debug print) whose message should be discarded.

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
Before:
* 804e1fa (HEAD -> main, origin/main) Add logging
| * c91e6fb (origin/feature/payments, feature/payments) Add payment API
| * aa122cc Add payment model
| * d31cf8f (origin/feature/legacy-ui, feature/legacy-ui) Legacy UI: old layout
| * 06d899b Legacy UI: old theme
|/  
* e7fbc38 Initial app

After:
* 0a7895f (HEAD -> feature/payments) Add payment API
* d7f67bd Add payment model
* 804e1fa (origin/main, main) Add logging
| * c91e6fb (origin/feature/payments) Add payment API
| * aa122cc Add payment model
| * d31cf8f (origin/feature/legacy-ui, feature/legacy-ui) Legacy UI: old layout
| * 06d899b Legacy UI: old theme
|/  
* e7fbc38 Initial app
```

**The `--force-with-lease` rejection message:**

```text
To /home/msis/cce5051-lab01-sandbox/ex07-origin.git
 ! [rejected]        feature/payments -> feature/payments (stale info)
error: failed to push some refs to '/home/msis/cce5051-lab01-sandbox/ex07-origin.git'
```

**What `--force` would have destroyed:** git push --force would have unconditionally overwritten origin/feature/payments with my local branch, silently deleting the colleague's newly pushed commit 2985b1f (Add payment validation) from the remote repository.

**The golden rule in your own words, with an example of when breaking it is acceptable:**

Never rewrite or rebase commits that have already been pushed to a shared branch where teammates are basing their work, because changing commit hashes causes everyone else's history to diverge. Breaking it is acceptable on a solo feature branch—or on a coordinated team branch to clean up history or fix its base before merging a pull request—provided everyone involved agrees beforehand and you push using --force-with-lease.

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
* eb979bc (try-ff) Add notification docs
* 0216021 Add SMS channel
* 97e6e02 Add email channel
| * c7f11ff (try-noff) Merge branch 'feature/notifications' into try-noff
|/| 
| * 8569ff9 (feature/notifications) Add notification docs
| * dbcd878 Add SMS channel
| * 7ded327 Add email channel
| | * 70a790b (try-squash) Add email and SMS notifications
| |/  
|/|   
* | 0ee5385 (HEAD -> main) Update license holder
|/  
* 7ad2f30 Initial notifier
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | Non-linear (merge bubble per feature; linear with `--first-parent`) | Yes | Yes (`git revert -m 1 <merge>`) |
| Rebase + fast-forward | Strictly linear | Yes | No (must revert each commit separately) |
| Squash | Strictly linear (one commit per feature) | No (collapsed into one commit) | Yes (`git revert <squash-commit>`) |

**Team recommendation (6 developers on a service with frequent releases):**

Merge commit (--no-ff). For a 6-developer service releasing frequently, git merge --no-ff provides the safest operational workflow: individual feature commits stay intact so git bisect can isolate exact bugs, git log --first-parent still gives a clean one-commit-per-feature release view, and any broken feature can be rolled back immediately in production with a single git revert -m 1 <merge> command.


## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

```text
/home/msis/cce5051-lab01-sandbox/ex09-agents-hub af1164b [main]
/home/msis/cce5051-lab01-sandbox/ex09-wt-auth    175db2c [agent/auth]
/home/msis/cce5051-lab01-sandbox/ex09-wt-billing 6f3b3ff [agent/billing]
/home/msis/cce5051-lab01-sandbox/ex09-wt-search  9059610 [agent/search]
fatal: 'agent/auth' is already used by worktree at '/home/msis/cce5051-lab01-sandbox/ex09-wt-auth'
```

**Strategy I chose to integrate the agents' work, and why:** I chose Rebase + fast-forward (git rebase followed by git merge --ff-only). As seen in Exercise 8, this strategy keeps main completely linear without merge bubbles, while preserving each agent's cleaned-up feature commits and my CHANGELOG.md commits as distinct steps—making git log easy to scan and git bisect accurate if a regression shows up later.

**Billing's wrong base: what goes wrong and how I fixed it:** agent/billing was branched off agent/auth instead of main. If I simply ran git rebase main on agent/billing after rebasing agent/auth, Git would see the old agent/auth commits as new changes and replay them a second time onto main (causing duplicate commits and repeated config.py conflicts). To prevent this, I fixed agent/billing first—before agent/auth's hashes changed—by running git rebase --onto main agent/auth in ex09-wt-billing, which stripped out the agent/auth commits and rebased only the billing commits directly onto main.

**Final `git lg` of main:**

```text
* 0fd3d29 (HEAD -> main) chore: restore APP_NAME in config.py
* 8c0ce85 docs: record billing changes in CHANGELOG
* 57ba1df Add billing selftest
* e9bcdc7 Add invoice model
* 73a3fee docs: record search changes in CHANGELOG
* fdf3e0b Add search module
* ef85452 docs: record auth changes in CHANGELOG
* 2015de1 Add auth module
* 63e82ad Add session TTL setting
* af1164b Raise default timeout to 30s
* 039ca14 Initial agents-hub
```

**Two advantages of worktrees over separate clones, and one risk:**

**Advantages:** (1) All worktrees share a single `.git` object store, saving disk space and avoiding redundant clones/fetches; (2) all worktrees share the exact same branch namespace, so commits made in one worktree are immediately visible in every other worktree without pushing or fetching. **Risk:** Because all worktrees share the same repository state (and Git locks a branch from being checked out in two worktrees at once), an uncoordinated `git prune`, hook/config edit, or destructive ref operation affects every active worktree at once.

## Evidence tasks

- **E1 merge commit (hash):** ac4151922744a05f58f20c519097671bc1526563
- **E2 pull request URL and merge button used:** https://github.com/Annson17/cce5051-lab01-261100670032/pull/1 — merged using Create a merge commit

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
Result: 62 passed, 0 failed  (git 2.56.0)
Result: 5 passed, 0 failed  (git 2.56.0)
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which
integration strategy would you recommend for feature branches, and why? What does the team give
up with your choice?

I recommend merge commits (git merge --no-ff) (or squash and merge if PRs are kept small and atomic).
 For a 6-developer team shipping several times a week, --no-ff keeps every individual commit intact so git
 bisect can pinpoint exact bugs, while allowing a broken feature to be rolled back cleanly in one step with
 git revert -m 1 <merge-sha>. What the team gives up is a strictly linear commit graph, though git log
 --first-parent still provides a clean one-line-per-feature view of releases.

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one
situation where breaking it is acceptable, and what the team must do to make it safe.

Never rewrite or rebase commit history that has already been pushed to a shared branch where teammates are basing their
 work, because rewriting creates new commit hashes and forces everyone else's branches to diverge. Breaking it is
 acceptable on a solo feature branch—or on a coordinated team branch to clean up WIP commits or update its base
 before merging a PR—provided everyone working on that branch agrees beforehand and the push is done using 
--force-with-lease.

**D3. `--force-with-lease`.** Explain exactly what the "lease" checks, and describe a situation
where even `--force-with-lease` can overwrite a colleague's work.

It checks that origin/<branch> still matches your local remote-tracking ref (refs/remotes/origin/<branch>), rejecting the push if a teammate pushed new commits. It can still overwrite their work if you run git fetch (updating your local tracking pointer) and immediately run git push --force-with-lease without integrating their commits first.

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one
repository. Why are worktrees a better fit than three clones? What new risk do they introduce,
and how would you manage it?

Worktrees share one .git object store and branch namespace, saving disk space, making agent commits immediately visible without push/fetch, and locking branches against duplicate checkouts. The risk is shared repository state (an uncoordinated git prune or hook/config change affects every worktree), which I manage by keeping each agent on its own branch/worktree and integrating sequentially from main.

**D5. Recovery.** A teammate says *"I ran `git reset --hard` and lost a day's work"*. What
questions do you ask first, and what will you try, in order?

First, ask if the work was committed, staged (git add), or untracked, and whether git gc/git prune was run. Then recover in order:

Committed: Find the pre-reset hash in git reflog and restore it with git switch -c recovered <sha>.

Staged only: Run git fsck --lost-found and recover dangling blobs from .git/lost-found/other/.

Unstaged/untracked: Check editor local history (e.g., VS Code Timeline), since Git never stored those files.
---

## Declaration

- **AI assistance used:** yes
- **If yes, which tool and for what:** Gemini — used for step-by-step guidance on Git workflows and explaining concepts.

I confirm that all command output above was produced in my own terminal, and the explanations are
my own.
