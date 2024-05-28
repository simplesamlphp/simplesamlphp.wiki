
## Failed to login to the admin page with and error message "Admin password not set to a hashed value"

  As of SimpleSAMLphp 2.3 the handling of the `auth.adminpassword` variable was changed to not allow raw passwords to be stored in the configuration any more. If you are seeing this error then you are likely to be upgrading from an older (2.2 or less) SimpleSAMLphp and have not updated your config.php/`auth.adminpassword` value.

  To update your `auth.adminpassword` you should:
* See the current password in your config.php/`auth.adminpassword`
* run ./bin/pwgen.php
* supply your current password
* copy the hash value shown by pwgen.php
* update your config.php/`auth.adminpassword` to be this hash value.
* retry the login to the admin page using your password and you should not see this error any more.

