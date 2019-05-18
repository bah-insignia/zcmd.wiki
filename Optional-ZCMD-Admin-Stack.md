You can configure your environment to always fire up an arbitrary "admin stack" of your choosing.  For example, if most or all of your stacks work with a mysql database, you might want to fire up a stack that has phpmyadmin already configured to connect with any one of them.

# Content of This Stack
An admin stack is just a normal zcmd stack like any other.  The only thing special about it is that you put into that stack anything you want fired up and available anytime you fire up any other stack.

# How To Define
There are two ways to define a ZCMD Admin Stack.

## Option 1
Define your stack in the $HOME/docker-repos/zcmd-admin-docker/stack folder.  By default, if zcmd sees that path exists, it issues a "zcmd up" there.

## Option 2
Define your stack anywhere you want and then declare an environment variable named **CUSTOM_ADMIN_STACK_PATH** in either your custom-profile.env or your team-profile.env to point to it.
