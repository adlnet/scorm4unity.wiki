I've just finished trouble shooting a tricky bug in version 1.0. This bug had several steps, involving a user forced to use IE 8, and running Oracle iLearning. There were several issues in this setup - see the list of bugs for details. In response, I've patched and updated the Toolkit. This version is 1.1. 

* Added comments to exported manifest to correctly identify the UnityScorm Toolkit as the generator
* Added options to the packager to build packages in 2004 v4, v3, and v2, as well as 1.2
* Fixed crash that occurred when console.log was not available
* Fixed crash when the API returns NULL
* Fixed bug where the menuitem that creates the ScormManager object did not attach the script correctly
