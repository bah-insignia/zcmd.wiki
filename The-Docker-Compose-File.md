What is Docker Compose?
-----------------------
This is a fundamental docker technology that enables grouping and networking of collections of containers using a declarative YML file to construct them.  See the [docker documentation on that subject](https://docs.docker.com/compose/overview/) for more information.

What does ZCMD Do to Docker Compose?
------------------------------------
The ZCMD framework does NOT alter the syntax of the docker-compose.yml files.  Instead, it simply makes available to those files preset environment values that it reads from stack.env and other sources such as your team-profile.env and your custom-profile.env.

In this way ZCMD does not hold you back in any way from utilizing the latest versions and features of Docker Compose files as they become available.

Placing and Naming Your Docker Compose File
-------------------------------
The ZCMD framework expects to find your file having the name `docker-compose.yml` in the same folder where it finds a stack.env file.

