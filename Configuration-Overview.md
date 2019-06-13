The ZCMD framework is intended to be installed into the home folder (e.g., $HOME) of each user.  

# Terminal Environment Updates
Update your ".bashrc" file, or ".profile" and log back in.

```
export ZCMD_HOME="$HOME/zcmd"
PATH="$PATH:$ZCMD_HOME/devutils"
alias cdutil=". ${ZCMD_HOME}/devutils/cdutil.sh"

alias python="python3"
alias pip="pip3"
```

# Configuration File Updates
You should plan on filling in the following two configuration files after cloning the zcmd repo:

| Path | Description |
| ---- | ----------- |
| $HOME/zcmd/custom-profile.env | User specific configuration settings.  This file is required.  For more information, see the custom-profile-template.env file. |
| $HOME/zcmd/team-profile.env | Team shared configuration settings.  This file is optional.  For more information, see the team-profile-template.env file. |


[< Previous](Home)  ||  [OS Specific Installation Tips >](OS-Specific-Installation-Tips)