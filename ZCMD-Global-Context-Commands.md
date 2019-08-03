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
* zcmd run-image
* zcmd show-all-images
* zcmd show-all-staged
* zcmd show-image-tags

## Complete Listing of Commands
You can see all the available commands and command aliases by typing this command anywhere ...

  zcmd --help
