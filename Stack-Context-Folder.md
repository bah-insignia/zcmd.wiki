A stack context folder is any folder that contains a **stack.env** file.  The zcmd utility can be used to fire up, shut down, and do various other things to collections of Docker containers defined in that folder.

# Minimum Contents of Folder
* stack.env (See [wiki page](https://github.com/bah-insignia/zcmd/wiki/Stack-Context-Environment-File))
* docker-compose.yml (See [wiki page](https://github.com/bah-insignia/zcmd/wiki/The-Docker-Compose-File))

# What to Do There
Execute commands to fire up, shut down, and perform stack specific operations on the stack of containers represented by the contents of this folder.  Learn more about available commands at the https://github.com/bah-insignia/zcmd/wiki/ZCMD-Stack-Context-Commands page.
