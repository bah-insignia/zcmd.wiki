There are several ways to customize, extend, or enhance the ZCMD framework.

# Enhancing the Core Framework
Since zcmd expects that the ZCMD_HOME/devutils folder is in your path, anything you type into the console has the potential of invoking a helper utility in that folder.  This is the premise of how the cdutil.sh feature works and also the reason typing zcmd at the console invokes the core framework.

## Adding New Utilities
Simply add your new command as an executable script into the ZCMD_HOME/devutils folder.  You will find there are already some helper utilities there with "git-" name prefixes and "s3" name prefixes.

## Adding New Commands to the Core
Fundamentally, zcmd looks for a script with a name matching whatever the first argument passed to zcmd was.  For example, when you type "zcmd up" the utility looks for a script called "up" and if it finds it, it runs it.  That's it.  Where does it look for this script?  That depends on the zcmd context.

![Core Folders](https://github.com/bah-insignia/zcmd-docs/blob/master/category/core/images/folders.png)

If you invoked zcmd from a machine folder, it will look for a matching name in the **zcmd_helpers/machine** folder.  If you invoked it from a stack folder, it will look for a matching name in the **zcmd_helpers/stack** folder.  If it fails to find a match in the appropriate context folder or your are not invoking it from either context, it tries to find a match in the **zcmd_helpers/global** folder.
