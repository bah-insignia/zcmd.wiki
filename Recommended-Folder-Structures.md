# Where to Install the ZCMD Framework

```
$HOME/zcmd
```

# Where to Install Stack Context Folders
Create a folder called "docker-repos" in your $HOME folder and place the individual stacks there.  Here is an example with two separate zcmd stack context folders.
 
* $HOME/docker-repos/zcmd-demo-stack
* $HOME/docker-repos/zcmd-admin-docker

## How to Structure Stack Context Folders
The ZCMD framework does not require any particular folder structure here.  However, these are recommended best practices:

| Path | Purpose |
| ---- | ----------- |
| /    | Place a README.md here to describe your ZCMD Stack of containers |
| /stack | This is where you define your stack.  At minimum, place the **stack.env** and **docker-compose.yml** here. |
| /runtime-shared-files | If you have runtime files bound to the host in your docker-compose.yml, consider placing them into subdirectories under this path. |

Benefits of following the above conventions include smarter output options when using the cdutil utility.

# Where to Install Machine Context Folders
$HOME/docker-repos/zcmd-docker-images

## How to Structure Machine Context Folders
Place the **Dockerfile** and the **machine.env** file into the same folder.

