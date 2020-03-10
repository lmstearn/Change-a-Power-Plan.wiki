Welcome to the Change-a-Power-Plan Wiki!

This function can change a Windows computer's power plan during the runtime of the calling script, and, upon script exit,  revert to the default power plan active at the beginning of the script's execution.
An array of power plan names is returned on the first call of the script with no parameters.
The second call changes a plan by name parameter, the last call reverts the plan and cleans up objects used.

The script is of little use for a rig with the "Modern Standby" feature.

## Changelog:
* V1
* Original
* v1.1:
* Fixed Oops in oldSchemeGUID & oldDesc cleanup.
* v1.2:
* Reformat code, & error checking
* v1.3
* Only one messagebox popup required
* Improve Example