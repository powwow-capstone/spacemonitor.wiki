[Regarding submodules within the superproject](https://medium.com/fiverr-engineering/working-with-git-submodules-ec6210801e07):
> Think of the commit ID as a version. Across branches and tags, the commit ID is what’s important. If we commit and push to a submodule, The main project’s repo now points to our current submodule’s commit. Now we need to commit the update to the main project.**

### Table of Contents
**[Point to a Branch in a Submodule](#point-to-a-branch-in-a-submodule)**<br>
**[Automatic Fetch and Rebase Submodule](#automatic-fetch-and-rebase-submodule)**<br>
**[Checkout Branch and Pull](#checkout-branch-and-pull)**<br>
**[Pushing from a Project with Submodules](#pushing-from-a-project-with-submodules)**<br>
**[Recursively Creating Branches](#recursively-creating-branches)**<br>
**[Show Updates to Submodules](#show-updates-to-submodules)**<br>
**[Reset All Changes](#reset-all-changes)**<br>
**[Notes and Miscellaneous](#notes-and-miscellaneous)**<br>

## Point to a Branch in a Submodule
**This is a Git configuration**

Set the project to always update from a specific module’s branch (latest commit). Usually we’d set this to ‘master’ or ‘stable’.
```
git config -f .gitmodules submodule.<MODULE_NAME>.branch <BRANCH_NAME>
```
Next time we update submodules, the latest commit in the specified branch will be checked out.

## Automatic Fetch and Rebase Submodule
If we don’t want to navigate into the module and fetch it manually, we can update from the remote repository. Now we only have to commit the change in your parent project.
```
git submodule update --remote --rebase
```

## Checkout Branch and Pull
```
git submodule foreach --recursive git checkout <BRANCH_NAME>
git submodule foreach --recursive git pull origin <BRANCH_NAME>
```

## Pushing from a Project with Submodules
**Make sure that your submodule branches and root repo branch are on the intended branches for commits**

A note from [stackoverflow](https://stackoverflow.com/questions/39672720/checkout-branch-in-git-submodule):
> A submodule is always checked out as a detached HEAD (meansing at a SHA1). When you change that, and make any new commit (or change the current commit by a branch checkout), don't forget to: 1) push that commit to the submodule repote repo (its own origin) 2) go to the parent repo, and add, commit and push the new submodule SHA1. The parent repo stores said submodule SHA1 as a gitlink, a special entry in its index

### Example
As an example, I've updated a file in the `frontend` submodule directory and I want to push my updates to BOTH the superproject repo and the corresponding submodule repo. Running `git status` in the project root directory produces the following output:
```
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
  (commit or discard the untracked or modified content in submodules)
	modified:   frontend (modified content)

no changes added to commit (use "git add" and/or "git commit -a")
```

#### Method 1
```
git push --recurse-submodules=check origin <BRANCH_NAME>
```
From [Medium](https://medium.com/fiverr-engineering/working-with-git-submodules-ec6210801e07):
> [The “check” option will] block us from pushing to the project until all submodules have been pushed

#### Method 2 (risky)
```
git push --recurse-submodules=on-demand origin <BRANCH_NAME>
```
From [Medium](https://medium.com/fiverr-engineering/working-with-git-submodules-ec6210801e07):
> [The "on-demand" option will] go in each submodule and push it before pushing the parent project.




#### Method 3 (manual pushes)
1. Change to the modified/untracked directory.
```
$ cd frontend
```

2. Add and commit your changes to the submodule's own repository.
```
$ git add src/components/SimpleMap.js
$ git commit -m "Updated map"
```

3. Push your changes.
```
$ git push origin <BRANCH_NAME>
```

4. Return to the project root directory and run `git status`. Note that the frontend directory shows "(new commits)" instead of "(modified)" now
```
$ cd ..
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   frontend (new commits)

no changes added to commit (use "git add" and/or "git commit -a")
```

5. Add and commit the changes to the submodule.
```
$ git add frontend
$ git commit -m "Updated SimpleMap.js in frontend"
$ git push origin <BRANCH_NAME>
```

## Recursively Creating Branches
Optional: Stash ongoing work in several submodules
```
git submodule foreach 'git stash'
```

```
git submodule foreach 'git checkout -b newBranch'
```

## Show Updates to Submodules
**This is a Git configuration**

Set up Git to show updates to submodules on `git status`:
```
git config status.submodulesummary 1
```

## Reset All Changes
Reset all the changes and remove untracked files:
```
git submodule foreach git reset --hard
git submodule foreach git clean -fd
```

## Notes and Miscellaneous
[Tracking Branches in Submodules](https://stackoverflow.com/questions/1777854/how-can-i-specify-a-branch-tag-when-adding-a-git-submodule/18799234#18799234)