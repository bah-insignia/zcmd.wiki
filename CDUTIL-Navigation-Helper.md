The ZCMD framework includes a directory navigation helper called cdutil that presents you with a pick list of likely docker relevant folders you might want to 'cd' into as part of your zcmd activities.

For it to function, you have to add the following into alias into your environment.

> alias cdutil=". ${ZCMD_HOME}/devutils/cdutil.sh"

Consider adding it to your __.bashrc__ file so it is already setup when you open a terminal.

Configuration
-------------
The directories it searches for interesting folders are declared in the following configuration file ...

* $HOME/zcmd/plugins/configs/cdutil.env


