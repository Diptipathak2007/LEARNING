# I Used Git Wrong for Years — Git Mastery & Interview Prep Notes

**Source:** [I Used Git Wrong for Years. What senior developers do differently… (Rupal Singhal / Medium)](https://medium.com/@rupalsinghal/i-used-git-wrong-for-years-634cb758ac9e)  
**Author:** Rupal Singhal

---

## 1. Key Takeaways from the Article

### A. The "Survival Mode" Trap
- Many developers spend years treating Git as a **glorified "save button" or remote backup tool**:
  - Repetitive `git add .` $\rightarrow$ `git commit -m "fix"` / `"oops"` / `"final fix"` $\rightarrow$ `git push`.
  - Reaching for the nuclear option (`git reset --hard`) whenever a branch gets tangled.

### B. The Senior Mindset Shift
- **Git Is a Ledger of Project States, Not Backup Storage:** Senior engineers treat Git as a **structured timeline** for collaboration, debugging, and understanding *why* a change was made months later.
- **Atomic, Intentional Commits:** Each commit should represent one logical, self-contained unit of change (so it can be reviewed, reverted, or cherry-picked cleanly without dragging unrelated edits along).

### C. High-Leverage Git Habits
- **Inspect Before Committing:**
  - `git status` — verify tracked/untracked state before staging.
  - `git diff --staged` — review the exact diff about to enter history.
  - `git add -p` — stage specific **hunks** interactively instead of dumping entire files (`git add .`), keeping unrelated changes out of a commit.
- **Safe Context Switching & Debugging:**
  - `git stash` — cleanly shelve work-in-progress without making throwaway commits.
  - `git bisect` — binary-search commit history to pinpoint the exact commit that introduced a bug or regression.
  - **Safe history navigation:** Using `cherry-pick`, `revert`, and clean rebasing instead of panicking with `reset --hard`.

---

## 2. Interview Preparation: Git & Workflow Q&A

**Q1: What makes a commit "atomic," and why do senior engineers care about it?**
> **Answer:** An atomic commit contains a single, complete logical change (e.g., one bug fix or one refactor) with tests/docs passing at that commit. It matters because it makes code reviews faster, allows `git revert` to undo a broken change cleanly without side effects, and makes `git bisect` pinpoint regressions accurately.

**Q2: How do you avoid accidentally committing debug logs or unrelated changes?**
> **Answer:** Use `git add -p` (patch mode) to review and stage individual hunks rather than running `git add .`, followed by `git diff --staged` to inspect the exact snapshot before committing.

**Q3: When should you use `git revert` vs. `git reset`?**
> **Answer:**
> - **`git revert <commit>`** creates a *new* commit that undoes an earlier one—safe for **shared/pushed branches** because it preserves history.
> - **`git reset`** moves the branch pointer backward (rewriting history)—only safe on **local, unpushed** commits (and prefer `--soft` or `--mixed` over `--hard` unless you intentionally want to discard working tree changes).

**Q4: How do you find which commit broke a feature or degraded performance?**
> **Answer:** Use **`git bisect`**: mark a known `good` commit and the `bad` commit, and Git binary-searches the history in $O(\log N)$ steps—testing each midpoint (manually or via `git bisect run <test-script>`) until the exact offending commit is isolated.

**Q5: What's the difference between `git merge` and `git rebase`?**
> **Answer:** `git merge` preserves exact chronological branching history with a merge commit. `git rebase` replays your feature commits on top of the latest target branch, producing a clean, linear history. Rule of thumb: rebase local feature branches to stay up to date, never rebase shared public branches (like `main`).

---

## 3. Specific Takeaways for You as an R&D Engineer

1. **Git History Is Your Lab Notebook:**
   - In R&D, you run experiments, tune hyperparameters, and refactor prototypes. Keeping atomic commits (e.g., separating a data-loader fix from a model architecture change) lets you **reproduce exact experimental baselines** and roll back cleanly.
2. **Automate Regression Hunting with `git bisect run`:**
   - If a benchmark score drops or latency regresses across 50 commits, you can point `git bisect run ./bench.sh` at an automated evaluation script and let Git find the exact commit that caused the regression.
3. **Treat `git reflog` as Your Safety Net:**
   - Even if a rebase or reset goes wrong locally, `git reflog` tracks recent `HEAD` positions so you rarely actually lose committed work—no need to fear exploring cleaner Git workflows.

