## Table of Contents

- **[General Helpers](#General-Helpers)**
- **[Form Helpers](#Form-Helpers)**
- **[Request Helpers](#Request-Helpers)**
- **[Response Helpers](#Response-Helpers)**


### General Helpers:

**Get Application instance**
```php
app()
```
**Get config data**
```php
config('app', 'timezone');
```
**Get env data**
```php
env('APP_NAME', 'default');
```
**View the data in details then exit the code**
```php
dd([1,2,3]);
```
**View the data in details**
```php
dump();
```
**Set page title**
```php
setTitle();
```
Example:
```php
<?php setTitle('login');?>
```
**Get page title, Use it in title tags**
```php
getTitle();
```
Example:
```php
<title><?= getTitle() ?></title>
```
**Get session instance**
```php
session();
```
**Get flushMessage instance**
```php
flushMessage();
```
**Get auth instance**
```php
auth();
```
Example:
```php
// By default "web" will get the guard.
auth()->user();
```
```php
// When using multiple guards, you can switch guards.
auth()->guard('editor')->user();
```
**Get bcrypt password**
```php
passwordHash('password');
```
**Get event instance**
```php
event();
```
**Get app base path**
```php
basePath();
```
**Get app url**
```php
url();
```

### Form Helpers:

**Set new CSRF value**
```php
setCsrf();
```
Example:
```php
<form>
    <?=setCsrf()?>
</form>
```
**Check CSRF is valid or not, return bool**
```php
isCsrfValid();
```
**Set form method, like put/patch/delete**
```php
setMethod('delete');
```
Example:
```php
<form>
    <?=setMethod('delete')?>
</form>
```

**Get errors data from  flush session by key**
```php
errors($key);
```
Example:
```php
<?=errors($key)?>
```
**Get error data form flush session**
```php
error()
```
Example:
```php
<?=error()?>
```

**Check if the error is set to session, return bool**
```php
hasError();
```
**Get success data form flush session**
```php
success();
```
Example:
```php
<?=success()?>
```
**Check if the success is set to session, return bool**
```php
hasSuccess();
```

### Request Helpers:

**Get request instance**
```php
request();
```
Example:
```php
request()->input();
```

### Response Helpers:

**The 'abort' function will display a view contents file with an HTTP error code
For example if you pass 404 to the function it will display a view file of 404 and throw the status code 404.**
```php
return abort(404, 'optional message');
```
**Redirect link**
```php
return redirect('/redirect-link');
```
**Create a new redirect response to the previous location**
```php
return back();
```
**Finds route by route name and redirect this route**
```php
return toRoute('users');
```
**Get the evaluated view contents for the given view**
```php
return view('welcome');
```
**Set the response status code with the view content**
```php
status();
```
Example:
```php
return status(200)->view('welcome');
```
**Set the view layout**
```php
layout();
```
Example:
```php
return layout('app')->view('welcome');
```