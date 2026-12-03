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
- **Final commit:** TODO  <!-- `git log -1 --format=%H` of your last commit -->
- **Git version:** git version 2.56.0

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
# Team

<<<<<<< HEAD
Lead: Ravi
||||||| e3937b5
Lead: TBD
=======
Lead: Asha
>>>>>>> feature/lead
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
<<<<<<< HEAD
def total_value(items, discount_pct=0):
    """Return the total value of (price, qty) items after a percentage discount."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 - discount_pct) / 100, 2)
||||||| 4920ff2
def total_value(items):
    """Return the total value of (price, qty) items."""
    return sum(line_total(p, q) for p, q in items)
=======
def total_value(items, tax_pct=0):
    """Return the total value of (price, qty) items including sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 + tax_pct) / 100, 2)
>>>>>>> feature/tax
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
| `--soft` | TODO |
| `--mixed` | TODO |
| `--hard` | TODO |

**Why the bug fix had to be a revert:** TODO

**Final `git lg`:**

```text
TODO
```

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
TODO
```

**Recovery commands:**

```bash
TODO
```

**Why the deleted branch was still recoverable:** TODO

**One loss the reflog cannot recover:** TODO

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
TODO
```

**Before / after `git log --oneline main..` and the tree ids:**

```text
TODO
```

**Why equal tree ids matter:** TODO

**Part B: reflog line and command used:** TODO

**When I'd use `squash` instead of `fixup`:** TODO

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
TODO
```

**The `--force-with-lease` rejection message:**

```text
TODO
```

**What `--force` would have destroyed:** TODO

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
TODO
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | TODO | TODO | TODO |
| Rebase + fast-forward | TODO | TODO | TODO |
| Squash | TODO | TODO | TODO |

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

```text
TODO
```

**Strategy I chose to integrate the agents' work, and why:** TODO

**Billing's wrong base: what goes wrong and how I fixed it:** TODO

**Final `git lg` of main:**

```text
TODO
```

## Evidence tasks

- **E1 merge commit (hash):** TODO
- **E2 pull request URL and merge button used:** TODO

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
TODO
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which
integration strategy would you recommend for feature branches, and why? What does the team give
up with your choice?

TODO

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one
situation where breaking it is acceptable, and what the team must do to make it safe.

TODO

**D3. `--force-with-lease`.** Explain exactly what the "lease" checks, and describe a situation
where even `--force-with-lease` can overwrite a colleague's work.

TODO

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one
repository. Why are worktrees a better fit than three clones? What new risk do they introduce,
and how would you manage it?

TODO

**D5. Recovery.** A teammate says *"I ran `git reset --hard` and lost a day's work"*. What
questions do you ask first, and what will you try, in order?

TODO

---

## Declaration

- **AI assistance used:** <yes/no>  <!-- replace with yes or no -->
- **If yes, which tool and for what:** TODO  <!-- write "n/a" if no -->

I confirm that all command output above was produced in my own terminal, and the explanations are
my own.
