## Create container
In ActivPass password entries are stored together in one
unit, this unit is called `container`. All entries from one
container are managed, stored, exported and encrypted together.
If no existing containers are found at startup, ActivPass
automatically displays the dialog to create a new container.

The name of a container is also its container ID, which means
that two containers cannot have the same name. The name must
also be compatible with the file system, because the container
file uses the name. The use of special characters is therefore
not recommended.

## Inital master password
When creating a container, the master password must be set.
However, the master password can also be changed later. The master
password is used to encrypt the container data and must be entered
each time the container is opened.

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/container-init.svg|width=800px]]

The master password is very critical for security. Since ActivPass
uses an offline system, there is no recovery option for the
container file. Nevertheless, the master password should be
long and complex enough to prevent brute force attacks.

> :warning: **If the master password is lost, access to all container data is lost forever**:
You need to take care of safekeeping