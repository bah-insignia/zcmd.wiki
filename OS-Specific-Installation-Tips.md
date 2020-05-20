The zcmd framework has been extensively tested and used on Linux and OSX operating system environments.  Those environments are very friendly to docker and the framework.  Windows is getting friendlier, but still has some bear traps.

## OSX Environment Configuration Tips
Congratulations!  You are in a very friendly environment for Docker and its helper frameworks!
1. Install latest Docker Desktop for Mac 
1. Consider installing homebrew for other command line utilities
1. Use git clone to install zcmd folder at $HOME
1. Update your .profile/.bashrc as described in the main README of zcmd
1. You can use all the zcmd options from the console, no sweat.

One observed quirk: File ownership restrictions set at the host OSX level are not respected from inside running docker linux containers.

## Linux Environment Configuration Tips
Congratulations!  You are in the friendliest environment for Docker and its helper frameworks!
1. Install Docker from the command line (e.g., sudo apt-get commands)
   * https://docs.docker.com/install/linux/docker-ce/ubuntu/
   * https://docs.docker.com/compose/install/
1. Use git clone to install zcmd folder at $HOME
1. Update your .profile as described in the main README of zcmd
1. You can use all the zcmd options from the console, no sweat.

No quirks.  Enjoy.

## Windows Environment Configuration Tips
Are you wearing a helmet?  You should wear a helmet.
1. Install latest Docker Desktop for Windows
1. Install one or both of the following:
  * Windows Linux Subsystem (available for Windows10 pro as free feature) *BEST OPTION*
  * Install git bash console along with git (https://git-scm.com/downloads) *NOT IDEAL*
3. At 'linux' console $HOME, Update your .profile/.bashrc as described in the main README of zcmd
3. AND You can use all the zcmd options from one or both consoles IF you follow tricks desribed at https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly

Also, if using Windows with WSL older than v1801, be very careful WHERE you place your files.  Warning is explained at https://devblogs.microsoft.com/commandline/do-not-change-linux-files-using-windows-apps-and-tools/

Use the `zc-wslfixer.sh` helper script before launching your stacks. That script ensures the docker-compose filesystem can map to the actual Windows filesystem. Also ensure that you have enabled file sharing in your Docker for Windows settings.

Good luck!  (Might get smoother with next release of Windows Linux Subsystem later in 2020.)

