# Flip

`flip` is our server. It has following use cases:

* PostgreSQL Database for the results from the BeesBook Pipeline
* Jenkins Server: Build and test our projects
* Train neuronal networks on a graphic card

Debian 8.2 runs on `flip`.

## Get an account

Send [nebw](https://fubioroboticslab.slack.com/messages/@ben/) a message with
your ssh key.

See [this github documentation](https://help.github.com/articles/generating-ssh-keys/)
on how to create a ssh key.

## Use Docker


Docker is used to keep main system clean and the work spaces separated.
Have a look at our maintained
[DockerFiles](https://github.com/BioroboticsLab/DockerFiles).  There you will find
 more info about which docker files are suitable for your use case.

Checkout the docker
[documentation](https://docs.docker.com/engine/userguide/basics/) if you are not
familiar with docker.


## File system

```
- /home             1TB
- /var              2.1TB       - Reserved for PostgreSQL Database
- /mnt/storage      5TB         - NAS for big files, where high latency is ok
```

## Administration

Current administrator of flip is [ben](https://github.com/nebw).

### Restart policy
Announce flip downtime on the #flip slack channel.
wait 15 minutes. Check if you can connect from another pc or connection.
If nobody raises concerns, reboot flip, else agree over slack on the further procedure.
If anybody announced on the #flip slack channel that she needs flip to be running no matter what, flip
will not be rebooted.

With this procedure flip can be restarted fast and still no work should be lost.

### Add new user

There exists a utility script to create new users:

```
$ biorobtics_add_user.sh <username>
```

This will create a new user and a new group with the same name as the user.
The new user will be added to the  `audio`, `video`, `docker` and `beesbook` groups. The default password is the username. The password should be changed by the user.



