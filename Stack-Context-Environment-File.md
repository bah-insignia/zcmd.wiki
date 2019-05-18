The stack context folder always has an environment file named "stack.env".  Values supported by that environment file include the following.

|Variable|Required|Description|
|--------|--------|-----------|
|PROJECT_NAME|Yes|The name of this stack.  Generally the same name as the folder.|
|PREREQUISITE_STACK_PATHS|No|String of paths to other stack context folders which this stack requires to also have running.  The zcmd process will automatically start those stacks if they are not already running.|
|PUSH_VARS|No|See the section below that explains pushing values from stack.env into your docker-compose.yml file.|

# Other Required Content
The top of the stack.env file must have the following commands.

```
#!/bin/bash
source $ZCMD_HOME/devutils/default-docker-env.txt
```

## Pushing Values to the Docker Compose File
The bottom of the file MUST push values expected by the docker-compose.yml file.  Push values by adding lines like the following to the bottom of the stack.env file.

```
PUSH_VARS="$PUSH_VARS expectedvarname='valuetoassign'"
```

In the above example, the expectedvarname should be the variable named used in the docker-compose.yml file.  For example, if your docker-compose.yml binds port 80 to a variable declared as ${WEB_PORT80} and internally your stack.env assigns 12345 to a variable called MYPORT80, the Push Values line would look like this.

```
PUSH_VARS="$PUSH_VARS WEB_PORT80='$MYPORT80'"
```


