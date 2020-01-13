### Table of Contents
**[Checkout Branch and Pull](#checkout-branch-and-pull)**<br>
**[Pushing Submodule Changes](#pushing-submodule-changes)**<br>
**[Recursively Creating Branches](#recursively-creating-branches)**<br>
**[Notes and Miscellaneous](#notes-and-miscellaneous)**<br>

## Checkout Branch and Pull
```
git submodule foreach --recursive git checkout <branch>
git submodule foreach --recursive git pull origin <branch>
```

## Pushing Submodule Changes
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
git push --recurse-submodules=on-demand
```
From the [git-scm tutorial](https://git-scm.com/book/en/v2/Git-Tools-Submodules):
> [The "on-demand" option will] go into each submodule and manually push to the remotes to make sure they’re externally available and then try this push again.


#### Method 2
```
git push --recurse-submodules=check
```
From the [git-scm tutorial](https://git-scm.com/book/en/v2/Git-Tools-Submodules):
> The “check” option will make push simply fail if any of the committed submodule changes haven’t been pushed.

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
$ git push origin <branch>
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
$ git push origin <branch>
```

## Recursively Creating Branches
Optional: Stash ongoing work in several submodules
```
git submodule foreach 'git stash'
```

```
git submodule foreach 'git checkout -b newBranch'
```
## Notes and Miscellaneous
[Tracking Branches in Submodules](https://stackoverflow.com/questions/1777854/how-can-i-specify-a-branch-tag-when-adding-a-git-submodule/18799234#18799234)