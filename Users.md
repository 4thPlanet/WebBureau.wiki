# Users

The users module is primarily used for rights management.  A user belongs to any number of groups, which have access to any number of rights.  Please note that rights are inclusive.  This means if a user belongs to any group which has access to right R, the user will have that right, regardless of how many groups that user belongs to, which does not have access to right R.

## Default Groups

Web Bureau comes pre-packaged with 3 groups.  While the rights each of these groups has can be modified to your particular applications needs, these groups should NOT be renamed, as they are considered "standard" and are used in code throughout the system.

* Admin - Administrators of the web application.
* Registered User - Anyone with a login should have access to this account.
* Guest - Anyone who is not logged in.  As the User Log In right is required to log in, it is highly recommended guests are given this right.