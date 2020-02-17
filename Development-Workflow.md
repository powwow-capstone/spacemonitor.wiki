![gitflow](https://github.com/powwow-capstone/spacemonitor/blob/master/wiki/images/gitflow.png)

## Switching between the staging and production environments 

The `dev` and `prod` files are quick and dirty bash scripts for switching between the development (staging branches) and production (master branches) development environments respectively across both submodules and the superproject repository.

**Note that these scripts both call `git submodule update --remote --merge` and will merge with the remote superproject branch for the branch that each submodule is on**

Make the files executable by running the following in the project root directory:
```
$ chmod u+x prod
$ chmod u+x dev
```

For switching to the production environment:
```
$ ./prod
```

For switching to the development environment:
```
$ ./dev
```

## Frontend Environment Variables and Docker
To run docker using the environment variables configuration for either the development or production environment:
1. From the superproject root direction, open `docker-compose.yml` for editing 
2. In the frontend service, change the `env_file` value to either `.env.development` or `.env.production`
```
  ...

  frontend:
    build: ./frontend
    expose:
      - 3000
    ports:
      - 3000:3000
    env_file:
      - .env.development <-- change this!!
  ...
```