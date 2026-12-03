# PR Integration Strategy

Strategy chosen: Create a merge commit (--no-ff).
Why: Keeping every individual commit preserves fine-grained history for git bisect, while the explicit merge commit records the PR boundary and allows reverting the entire feature in one step with git revert -m 1.
