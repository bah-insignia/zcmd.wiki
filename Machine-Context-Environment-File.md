The machine context folder always has an environment file named "machine.env".  Values supported by that environment file include the following.

|Variable|Required|Description|
|--------|--------|-----------|
|PUBLIC_IMAGE_NAME|Yes|The name used by zcmd to publish the image into the registry|
|LOCAL_IMAGE_NAME|Yes|The name used by zcmd to build the image locally|
|MACHINE_PORT80|No|The port number on the host that is mapped to port 80 in the running container when testing|
|MACHINE_PORT443|No|The port number on the host that is mapped to port 443 in the running container when testing|

# Other Required Content
The top of the machine.env file must have the following commands.

```
#!/bin/bash
source $ZCMD_HOME/devutils/default-docker-env.txt
```
