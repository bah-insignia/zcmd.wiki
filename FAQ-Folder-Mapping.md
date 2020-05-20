##  Why Map Folders of a Container to the Host File System?

You never have to map folders inside a container to a file system outside the container.  However, if you want to keep file content beyond the life of a Docker container, you should consider mapping the file/folders to the file system of the host it runs on.

##  Why Map Folders to a Bind Mount instead of a Named Volume?

Named volumes in Docker are terrific.  However, on Mac and Windows hosts they are *really difficult to access using conventional file system navigation tools*.

## My Bind Mount fails with a flood of error messages including something about "permission" issues

This is more likely to happen on a Windows or Linux host than it is on a Mac OSX host.  Mac seems to go pretty light on enforcing file and folder ownership security conventions.  Windows seems to just fail at it.  Linux enforces the file/folder ownership and permission pretty strictly -- which is not a bad thing, but it does make it a bit tricky to get right sometimes.  A quick test on *most* Linux distros is to change your mount target on the host to be "/tmp".  If that change works without error, then the root cause of the bind mount failure probably is a permission issue.

### Strategies to fix Docker Compose Bind Mount failures

* Try setting all the permissions to 777 (e.g., sudo chmod 777 *)
* Find or create user accounts in the HOST and the CONTAINER that share the same UID.  Set the folder/files to be owned by the account that has the same UID in BOTH the host and the container.

**Steps Specifically for Windows 10 WSL**

1. Install your stacks into subdirectories of your Windows home folder. Generally this will be at `C:/Users/YOURNAME` in the Windows filesystem and at `/mnt/c/Users/YOURNAME` from the Ubuntu terminal.
1. Enable filesharing to your windows home folder (`C:/Users/YOURNAME`) in Docker Desktop for Windows Settings section.
1. Before starting your stack, run the `zc-wslfixer.sh` script. This mounts your home folder to `/c` so that docker-compose can properly bind to files in the filesystem.
1. Start up your stacks as you normally would, the binds should work for anything properly permissioned under your Windows home folder.
