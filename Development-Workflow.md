![gitflow](https://github.com/powwow-capstone/spacemonitor/blob/master/wiki/images/gitflow.png)

## EXPERIMENTAL: Switching between the staging and production environments 

The `staging` and `prod` files are quick and dirty bash scripts for switching between the staging (staging branches) and production (master branches) development environments respectively across both submodules and the superproject repository.

**Note that these scripts both call `git submodule update --remote --merge` and will merge with the remote superproject branch for the branch that each submodule is on**

Make the files executable by running the following in the project root directory:
```
$ chmod u+x prod
$ chmod u+x staging
```

For switching to the production environment:
```
$ ./prod
```

For switching to the staging (testing) environment:
```
$ ./staging
```