These are **zcmd** commands that can be executed from any folder.

# Examples
* zcmd _cat_default_env
* zcmd clear-staged-dumps
* zcmd container-terminal<br />
-_Short alias "ct" <br />_
-_Logs in as default web.mgmt user<br />_
-_Can log in as root by passing two parameters<br />_
`zcmd ct x root`
* zcmd ct
* zcmd kill-all-containers<br />
-_Option [-f]: will force command to bypass confirmation_<br />
`zcmd kill-all-containers -f`
* zcmd kill-container
* zcmd psa
* zcmd reclaim-space<br />
-_Mitigates a problem that plagues Docker for Mac where the host disk image grows until it takes up all available space. A combination of a bug in Docker for Mac and Docker's innate conservative garbage collection. After running this command, you'll have an exited container that needs to be cleaned up with "docker container prune"._
* zcmd run-image
* zcmd show-all-images
* zcmd show-all-staged
* zcmd show-image-tags

## See Detailed Help for Any Command
Type __zcmd --help <COMMAND>__ to see a complete description of what the command does and what arguments, if any, you can pass to the command.  For example, the following will show you all the information there is about the __container-terminal__ command ...

* zcmd --help container-terminal

## Complete Listing of Commands
You can see all the available commands and command aliases by typing this command anywhere ...

* zcmd --help
