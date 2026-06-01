# dmenu - dynamic menu (l0py2 fork)

dmenu is an efficient dynamic menu for X.

## Requirements

In order to build dmenu you need the Xlib header files.


## Installation

Edit config.mk to match your local setup (dmenu is installed into
the /usr/local namespace by default).

Afterwards enter the following command to build and install dmenu
(if necessary as root):

```sh
make clean install
```

## Running dmenu

See the man page for details.

## Updating the fork

Add the upstream remote if it does not exist already

```sh
git remote add upstream git://git.suckless.org/dmenu
```

Fetch and pull the upstream to the current branch

```sh
git fetch upstream
git pull upstream master
```
