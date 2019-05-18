If you have setup a private docker registry (alternative to the public docker hub) then you can have ZCMD stacks utilize them by declaring the following environment variables in your team-profile.env file.

|Name|Description|
|----|-----------|
|PRIVATE_DOCKER_REGISTRY|URI without protocol.  So, for example, if your private docker registry is at `https://private.bigfathom.org:5000` then the value assigned to this variable would be just be the `private.bigfathom.org:5000` text.|
|PRIVATE_DOCKER_FULL_REGISTRY|The full URI.  If you have already defined PRIVATE_DOCKER_REGISTRY, then simply assign the expression `https://${PRIVATE_DOCKER_REGISTRY}` to this variable.|

# How To Utilize Private Registry from Stacks
In your *docker-compose.yml* file, prefix your image names with `${PRIVATE_DOCKER_REGISTRY}`.  The zcmd utility automatically pushes that variable into the docker-compose.yml session.

For example, if you have a private image called `myappserver200` the entry in your docker-compose.yml file would look like this:

```
        image: ${PRIVATE_DOCKER_REGISTRY}/myappserver200:latest
```