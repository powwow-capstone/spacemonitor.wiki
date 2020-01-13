# Welcome to the SpaceMonitor wiki!

Production: http://space-monitor.herokuapp.com

Staging: http://space-monitor-staging.herokuapp.com

## References:
https://medium.com/@porteneuve/mastering-git-submodules-34c65e940407

https://git-scm.com/book/en/v2/Git-Tools-Submodules

https://medium.com/fiverr-engineering/working-with-git-submodules-ec6210801e07

## About the project repository structure
The project root directory currently has 3 main directories: `backend` (submodule), `frontend` (submodule), and `data_analysis`.

From [Atlassian's tutorial](https://www.atlassian.com/git/tutorials/git-submodule) on Git submodules:
> Git submodules allow you to keep a git repository as a subdirectory of another git repository. Git submodules are simply a reference to another repository at a particular snapshot in time. Git submodules enable a Git repository  to incorporate and track version history of external code.

* As noted above, each of the `backend` and `frontend` directories are submodules and are linked to our working repository as submodules. In order to commit changes in both the superproject repository and the corrpesonding Github repository, we need to commit changes to both the subrepos and the superproject repository. See more about commits in the "Committing to Github" section.

* The `data_analysis` directory is a regular directory.

Additionally, both the `frontend` and `backend` repositories each have a `staging` branch. Every push to the `master` branch of the `frontend` and `backend` repositories will be automatically deployed to the production instance of our Heroku web app. Every push to the `staging` branch of these repositories will be automatically deployed to staging (testing) instance of our Heroku web app.