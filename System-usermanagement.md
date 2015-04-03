This document aims to make the usermanagement system as easy to understand as posible.

###system_login
``` php
system_login($username, $password);
```
* $username; String, the username which you want to login with.
* $password; non-hash String, the password which you want to login with.

**This function will return a 0 or a 1. 1 indicating that the username and the password are correct. In order to login, you need to verify the login-session with system_login_verify.**

Example:
``` php
  $result = system_login("myusername", "mypassword");
  system_login_verify($result);
  /*At succes, the system will redirect you to admin.php.
    At fail, the system will redirect you to the loginform.*/
```

###System_loginform
``` php
system_loginform();
```
This will spawn a login- and

###System_register
``` php
system_register($username, $password, $email);
```
* $username; String, the username you want to register with
* $password; String, the password you want to register with
* $email; String, the email you want to register with

Example:
``` php
<?php
  system_register("myusername", "mypassword", "user@example.com")
?>
```

###system_getuserinfo
``` php
system_getuserinfo($username, $info);
```
Or
``` php
system_getuserinfo($userid, $info);
```

* $username; String, the username you want to get information about
* $userid; Integer, the userid you want to get information about.
* $info; String, The piece of information you want.

Example:
``` php
  $username = "admin";
  $info = "email";
  echo system_getuserinfo($username, $info);
  //this will return the email-adres of a user called "admin"
```

``` php
  $username = 1;
  $info = "email";
  echo system_getuserinfo($username, $info);
  //this will return the email-adres of a user with the ID 1.
```
