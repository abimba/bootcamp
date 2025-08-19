Git: Getting Started

 Basic Git Operations

 Git OperationsInstall Git: 

sudo apt update
sudo apt install
git --version

Configure Git: 

git config --global user.name "Andrew Bimba"
git config --global user.email "andrewbimba@gmail.email.com"

Cache Git credentials 

$ git config --global credential.helper store
$ git push 

Create a folder and initialize Git: 

mkdir devops-bootcamp
cd devops-bootcamp 
git init

Create README.md and push to GitHub/Bitbucket.

Excellent choice 👌 — you’ve already done the basics (init, add, commit, branch, merge).
Here’s a hands-on lab for Advanced Git Operations that mirrors what DevOps engineers often do in real projects.

🔧 Advanced Git Operations

Prerequisites

Git installed (git --version)

A GitHub repo to experiment with (create one named git-advanced-lab)

Basic knowledge of commits & branches

Interactive Rebase

Rebase is used to rewrite commit history.

# Clone your repo
git clone https://github.com/<your-username>/git-advanced-lab.git
cd git-advanced-lab

# Create a new branch
git checkout -b feature

# Add some commits
echo "line 1" >> file.txt
git add file.txt && git commit -m "Add line 1"

echo "line 2" >> file.txt
git add file.txt && git commit -m "Add line 2"

echo "line 3" >> file.txt
git add file.txt && git commit -m "Add line 3"

# Now squash commits interactively
git rebase -i HEAD~3

👉 In the editor, change pick to squash for the 2nd and 3rd commits.
This merges them into one cleaner commit.

Why?

Git history can get messy with multiple small commits (“fixed typo”, “minor change”).

Rebase lets you squash commits together into meaningful ones, making history cleaner.

It avoids “merge bubbles” that happen with frequent merges.

Real-world purpose:

Before merging a feature branch into main, you squash commits into a single logical unit of work.

Maintains professional, readable history for large teams.

Required in many teams that enforce linear history rules (no messy merges).

Keep Git history clean → faster onboarding, easier debugging.

Cherry-Pick

Take one commit from another branch into the current branch.

# Add a new commit on feature branch
git checkout feature
echo "urgent fix" >> fix.txt
git add fix.txt && git commit -m "Hotfix applied"

# Cherry-pick that commit into main
git checkout main
git cherry-pick <commit_hash>

Why?

Sometimes a fix is urgently needed in multiple branches (e.g., production hotfix AND development branch).

Cherry-pick lets you apply just one commit without merging the entire branch.

Real-world purpose:

Ops team discovers a security bug → fix is committed to develop.

Instead of merging unstable develop into production, you cherry-pick just the security fix commit.

Prevents risky merges while still patching prod quickly.

Apply hotfixes without merging unstable code → production safety.

Reflog & Recovering Commits

Git never really loses history; you can restore “lost” commits.

# Reset branch to previous commit (oops!)
git reset --hard HEAD~1

# Now recover it
git reflog
git checkout <commit_hash>

Why?

Developers often do git reset --hard or git rebase and “lose” commits.

Reflog keeps a local log of every action, so you can always recover work.

Real-world purpose:

You accidentally reset the wrong branch and think work is lost.

Instead of rewriting code, you use git reflog to recover the commit hash and restore it.

Saves hours of rework — especially important in incident response or when working under pressure.

Recover “lost” commits → prevents data loss under pressure.

Stashing Changes

Temporarily store changes without committing.

# Edit file
echo "work in progress" >> fix.txt

# Save changes to stash
git stash

# List stashes
git stash list

# Reapply stash
git stash apply

Why?

You’re in the middle of a feature, but need to quickly switch to another branch (e.g., urgent bugfix).

Your changes aren’t ready to commit, but you don’t want to lose them.

Real-world purpose:

While working on a new feature, a critical issue comes up in production.

You stash your current work, switch branches, fix the bug, push the fix, then reapply your stash and continue.

Increases flexibility & responsiveness in fast-moving environments.

Switch contexts fast without losing work → agility in support/ops teams.

Submodules

Used when you include another Git repo inside your repo.

# Add a submodule (example: a library repo)
git submodule add https://github.com/git/git.git external/git

# Initialize & update submodules
git submodule update --init --recursive

Why?

Sometimes you need to include another repo (library, config repo, toolset) inside your project.

Submodules let you link to another repo while keeping histories separate.

Real-world purpose:

A DevOps repo depends on a separate “infrastructure-scripts” repo.

Instead of copying files, you add it as a submodule, ensuring you always pull the correct version.

Common in microservices & infrastructure repos.

Share and reuse repos across projects → DRY (Don’t Repeat Yourself).

Bisect (Debugging with Git)

Git bisect helps you find the commit that introduced a bug. It uses binary search: it repeatedly checks the midpoint between a known good commit and a known bad commit until it finds the first bad commit.

Got it 👍 — let’s walk through how to use git bisect step by step, with examples.

🔎 What is git bisect?

git bisect is a tool that helps you find the commit that introduced a bug (or fixed one).
It uses binary search: it repeatedly checks the midpoint between a known good commit and a known bad commit until it finds the first bad commit.

🛠 Workflow

Start bisect:

git bisect start

Mark the bad commit (the one with the bug):

git bisect bad <commit>

or just:

git bisect bad   # defaults to HEAD

Mark a good commit (a commit where the bug wasn’t present):

git bisect good <commit>

Git checks out a commit halfway between good and bad.

You test your project:

If it has the bug → mark it bad:

git bisect bad

If it doesn’t have the bug → mark it good:

git bisect good

Repeat until Git finds the exact commit.

Reset to your original branch:

git bisect reset

✅ Example: Finding a bug

Let’s say:

The code worked fine at commit abc123.

The bug exists at current HEAD.

Step 1: Start bisect

git bisect start

Step 2: Mark current bad commit

git bisect bad

Step 3: Mark an older good commit

git bisect good abc123

Git now checks out a commit halfway between abc123 and HEAD.

Step 4: Test and mark

If bug appears:

git bisect bad

If bug not present:

git bisect good

Repeat until Git finds the commit.
Output will look like:

abcde12 is the first bad commit

⚡ Automating with a test script

Instead of manually testing, you can run a script that returns:

0 (success) → commit is good

1 (failure) → commit is bad

Example:

git bisect start
git bisect bad
git bisect good abc123
git bisect run ./test.sh

Where test.sh could be:

#!/bin/bash
make test   # returns nonzero exit code if tests fail

🧹 Cleaning up

When done:

git bisect reset

This puts you back on your original branch.

Why?

When a bug is introduced but you don’t know which commit caused it.

Instead of manually checking commits, bisect automates the search.

Real-world purpose:

Your application tests start failing, but the repo has hundreds of commits since the last known good state.

git bisect lets you binary-search commits until you find the exact one that broke it.

Saves huge time compared to manual debugging.

Perfect 👍 Let’s go through a real-life git bisect example where we use a test script to automatically find the commit that introduced a bug.

🔧 Scenario

You’re working on a Python project.

Running the unit tests used to pass.

At some point, a bug was introduced, and now pytest fails.

You want to find which commit introduced the failure.

Step 1: Start bisect

git bisect start

Step 2: Mark the current commit as bad

git bisect bad

Step 3: Mark an older commit as good

Let’s say you know commit abc1234 worked fine:

git bisect good abc1234

Git now checks out a commit halfway between.

Step 4: Write a test script

Create a script bisect-test.sh:

#!/bin/bash
pytest > /dev/null 2>&1

Why this works:

If all tests pass, pytest exits with 0 → Git marks commit as good.

If tests fail, pytest exits with 1 → Git marks commit as bad.

Make it executable:

chmod +x bisect-test.sh

Step 5: Run bisect automatically

git bisect run ./bisect-test.sh

Git will now:

Checkout different commits between good and bad.

Run your script each time.

Narrow down until it finds the exact commit that introduced the bug.

Step 6: Example output

You might see something like:

Bisecting: 12 revisions left to test after this (roughly 4 steps)
[45f9a12] Refactor database layer
Bisecting: 6 revisions left to test after this (roughly 3 steps)
[8c7d2e3] Add caching to API
Bisecting: 2 revisions left to test after this (roughly 1 step)
[a1b2c3d] Fix typo in query
a1b2c3d is the first bad commit

🎯 That means commit a1b2c3d introduced the bug.

Step 7: Reset back to your branch

git bisect reset

✅ That’s a real-life workflow:

Identify known good and bad commits.

Write a script that tests for the bug.

Run git bisect run.

Git finds the commit automatically.

✅ End of Lab – Deliverables

A cleaned-up commit history (rebased & squashed)

A cherry-picked hotfix applied to main

A stash workflow tested

Submodule added successfully

A Git bisect session to locate a “buggy” commit
