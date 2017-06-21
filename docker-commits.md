You can save the state of an open, running docker container by using the [commit](https://docs.docker.com/engine/reference/commandline/commit/) command. 

This is really useful for saving your Earth Engine authentication as well as any (interpolated) look-up tables. To see any running docker containers, open a new terminal and enter this command.

`docker ps`

This will create a table that looks something like this

```
CONTAINER ID        IMAGE                                          COMMAND                  `
892744370d3a        samsammurphy/ee-python3-jupyter-atmcorr:v1.0   "/usr/bin/
```

You can commit the running container to memory,the syntax from the [docs](https://docs.docker.com/engine/reference/commandline/commit/) is:

> docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]

which, in this case, could look something like this:

`docker commit 892744370d3a docker_hub_repo_name`

where 'docker_hub_repo_name' is the full name and tag of your docker repository (e.g. in my case it might be something like 'samsammurphy/ee-python3-jupyter-atmcorr-authenticated:v1.0')

