There are several ways to customize, extend, or enhance the ZCMD framework.

# Enhancing the Core Framework
Since zcmd expects that the ZCMD_HOME/devutils folder is in your path, anything you type into the console has the potential of invoking a helper utility in that folder.  This is the premise of how the cdutil.sh feature works and also the reason typing zcmd at the console invokes the core framework.

## Adding New Utilities
Simply add your new command as an executable script into the ZCMD_HOME/devutils folder.  You will find there are already some helper utilities there with "git-" name prefixes and "s3" name prefixes.

## Adding New Commands to the Core
Fundamentally, zcmd looks for a script with a name matching whatever the first argument passed to zcmd was.  For example, when you type "zcmd up" the utility looks for a script called "up" and if it finds it, it runs it.  That's it.  Where does it look for this script?  That depends on the zcmd context.

![Core Folders](https://github.com/bah-insignia/zcmd-docs/blob/master/category/core/images/folders.png)

If you invoked zcmd from a machine folder, it will look for a matching name in the **zcmd_helpers/machine** folder.  If you invoked it from a stack folder, it will look for a matching name in the **zcmd_helpers/stack** folder.  If it fails to find a match in the appropriate context folder or you are not invoking it from either context, it tries to find a match in the **zcmd_helpers/global** folder.

## What are Command Aliases?
Command aliases let you run a command along with preset argument values simply by running the command alias command.  For example, __ctxr__ is a command alias for the global __container-terminal__ command called along with the arguments __x__ and __root__.  Command aliases are simply files stored in the appropriate __.command-alias__ folder.  You will find the __ctxr__ command alias in the following path ...

* ~/zcmd/devutils/zcmd_helpers/global/.command-alias/ctxr

If you view its contents, you find it simply contains what you would have typed in the terminal yourself after the prefix zcmd ...

> container-terminal x root

There is a .command-alias folder for global, stack, and machine contexts.
 