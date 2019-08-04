ZCMD has built in features for working with Drupal assets (the shared and private files on the filesystem) and Drupal databases.

# Stack Environment Tweaks
Declare the following variables in your stack.env file.

|Name|Description|
|----|-----------|
|APP_PLATFORM_NAME|Assign value of 'drupal'|
|APP_PLATFORM_MAJOR_VERSION|Assign value of 7 or 8|
|WEB_DOCROOT_PATH|Path on the host to the docroot of the Drupal website|

# Drupal Aware Commands
Check out the help information for the following commands to learn more how they can help you with your Drupal environments.

* db-export
* export-assets-complete
* db-import
* import-assets-complete
* import-assets-subset
* webutil-import-db
