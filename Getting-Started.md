## Clone repository with submodules:
```
git clone --recurse-submodules https://github.com/powwow-capstone/spacemonitor.git
```
## Initialize submodules after regular cloning:
```
git submodule update --init
```

## Make submodules to track their respective remote branches (instead of being in detached HEAD state)
```
git submodule foreach -q --recursive 'git checkout $(git config -f $toplevel/.gitmodules submodule.$name.branch || echo master)'
```

## Display status of submodules when git status is invoked:
```
git config --global status.submoduleSummary true
```

## Pull superproject repository and update submodules automatically:
**Please read the block quote below regarding "git submodule update vs git submodule sync" before executing this command.**
<details>
  <summary>Click here to show the command</summary> 
  ```
  git pull "$@" && git submodule sync --recursive && git submodule update --init --recursive
  ``` 
</details>

["git submodule update vs git submodule sync"](https://stackoverflow.com/questions/45678862/git-submodule-update-vs-git-submodule-sync/45679261):
> Update is basically doing git pull in each submodule (except without a branch, since the main repo specifies a commit directly). 

> The tricky one is sync. Imagine you clone a project with submodules, then later the upstream project changes one of the submodules to point to a different URL.

> Your local copy of the submodule will still point to the old URL, since git never allows remote repositories to force a change to local configuration. You need to run git submodule sync to apply the remote repo's configuration to your local submodule repos.

> Note also that, if you are making changes to the submodules, you might want the URLs to mismatch even if the upstream never changed them ... but using multiple remote URLs is probably a better idea for that case.
