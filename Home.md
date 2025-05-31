Welcome to the pair-extraordinaire-achievement-collector wiki!


https://github.com/tig-bbit/Pair-Extraordinaire

Why this finally works without errors

	1.	git fetch --prune origin main + git checkout --detach origin/main
→ You always start each iteration from a pristine copy of origin/main, so there is zero divergence or “pull before push” errors.
	2.	git config user.name and git config user.email inside the loop
→ Ensures Git always has a valid committer identity in that ephemeral branch. Without this, git would complain “Committer identity unknown.”
	3.	--author="${COAUTHOR_NAME} <${COAUTHOR_EMAIL}>"
→ Explicitly sets the commit author to the SECONDARY account. GitHub shows that avatar as the primary contributor for that commit.
	4.	Co-authored-by: chrisbanas <bananas595@gmail.com> trailer
→ Tells GitHub to credit YOU (primary account) as the co-author. After the squash merge, both avatars appear on each commit, exactly the pattern required for the Pair Extraordinaire badge.
	5.	git push --force origin HEAD:"$REMOTE_BRANCH"
→ Wipes out any old badge-run-$i branch on the remote, avoiding “non-fast-forward” or “branch already exists” errors.
	6.	gh pr create / gh pr merge --squash --delete-branch
→ Opens a PR from badge-run-$i → main, then squash-merges it (the final merged commit includes both the author trailer and the co-author trailer), and automatically deletes the branch.