Welcome to the Auth-Server wiki!

# Auth server

This will detail about the Auth server written in php for native login,registration,forgot password and social login 
##
Note: array["reqstat"] = 200 will be present  in all the result set if the request is success. This explicitly says that your request is success

# Native Login

``` php
<?php
require_once __DIR__.'\Auth.php';
  $auth = new Auth();
  $result = $auth->nativeLogin("abcdef@gmail.com","Abcdef@89");
  // Do you business with the result 
  print_r($result);  
?>
```
The native login will provide the different results and all are listed below

**Response for success**:


Array ( [uuId] => 97290235179696130 [email_id] => abcdef@gmail.com [mob_no] => 9176894400 [reqstat] => 200 )

**Response for Required Param**:


Array ( [message] => required parameter missing [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => email [desc] => missing ) [1] => Array ( [field] => password [desc] => missing ) ) )

**Response for invalid Pram**:


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => email [desc] => Invalid emailId ) ) )


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => MobNo [desc] => Invalid mobile no ) ) )


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => password [desc] => incorrect password ) ) )


**Response for user id or mobile number not registered**:


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => mobile [desc] => incorrect mobile no/user not resgistered ) ) )

Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => mobile [desc] => incorrect email/user not resgistered ) ) )

# Native Registration

```php
<?php
require_once __DIR__.'\Auth.php';
$auth = new Auth();
 $result = $auth->nativeSignupAction("abcdef@gmail.com","9176999999","Welcome@123","Welcome@123",'[{"ipaddress":"192.1681.10","host":"domain.com"}]');
// Do the business with the result set 
  print_r($result); 
?>
```
The response for the registration is as below 

**Response for success**:


Array ( [uuId] => 97290235179696131 [email_id] => anand981795@gmail.com [mob_no] => 9176091991 [password] => c8c5e882ed21ecbc9a97a8e55880d6b231433dee5e3caec7c575fe83b80c0631 [reqstat] => 200 )

**Response for invalid paramas**:


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => email [desc] => Invalid emailId ) ) )


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => MobNo [desc] => Invalid mobile no ) ) )


Array ( [message] => invalid [reqstat] => 400 [parameters] => Array ( [0] => Array ( [field] => password [desc] => Password length should be greater than 6 and it should contain at least 1 number,1 caps & 1 symbol ) ) )


Array ( [message] => Confirm password and password doesnt match [reqstat] => 409 )

**Password properties**:

Password length should be greater than 6 and it should contain at least 1 number,1 caps & 1 symbol .if you have to set your own characteristics then you can set the regexp in config.ini under [regexp]

**Response for user already registered**:

Array ( [reqstat] => 409 [message] => Email already registered )


Array ( [reqstat] => 409 [message] => Mobile number already registered )

# Forgot password

``` php
<?php
require_once __DIR__.'\Auth.php';
  $auth = new Auth();
  $result = $auth->forgotPassword("abcdef@gmai.com",'[{"ipaddress":"192.1681.10","host":"domain.com"}]');
  print_r($result);  
?>
```

This will generate a token for resetting the password 

**Response for Success**:

Array ( [reqstat] => 200 [token] => 59a52684accc5 [emailId] => abcdefg@gmail.com )

**Response for invalid user id**:

Array ( [message] => Please provide valid user id [reqstat] => 404 )

# Reset Password 

``` php
<?php
require_once __DIR__.'\Auth.php';
$result = $auth ->resetPassword("59a516275fec3","gabcdef@gmail.com","Welcome@89","Welcome@89",'[{"ipaddress":"192.1681.10","host":"domain.com"}]');
// Do you business with the result set obtained
print_r($result);  
?>
```

**Response for Success**

Array ( [reqstat] => 200 [message] => password reset succesfully )

**Response for invalid token**:

Array ( [reqstat] => 400 [message] => token mismatch )

**Note:Token is valid for 24 hrs Only**


Array ( [reqstat] => 400 [message] => token expired)

**Response for invalid password**:

The password validation will be same as user registration





