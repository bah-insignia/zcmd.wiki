ZCMD stacks can be configured to load files for different environments by use of the following environment variable in the docker-compose.yml file ...

* ENVIRONMENT_CONTEXT

That variable contains the value you pass to __zcmd up__ as an argument.  For example, if you want to pass the value as DEV then start your stack like this ...

  zcmd up DEV

To start your stack with the value of PROD, start it like this ...

  zcmd up PROD

This value can be any text you choose it to be.

Examples in Docker Compose file
-------------------------------
Embed the variable into your volume declaration so that docker reads files from a path that incorporates the environment name.

```
    volumes:
      - type: bind
        source: ../runtime-shared-files/webserver/www
        target: /var/www
      - type: bind
        source: ./custom/${ENVIRONMENT_CONTEXT}/init/myinit.sh
        target: /var/bucket/myinit.sh  
```

Notice in the above example that the myinit.sh script loaded will depend on the ENVIRONMENT_CONTEXT value.  In this example if we start the stack with "zcmd up DEV" the file will be loaded from the "./custom/__DEV__/init/myinit.sh" path.  And if we start our stack with "zcmd up PROD" it will be loaded from "./custom/__PROD__/init/myinit.sh" instead.

