## Validate Permissions and Roles.

#### Validate Roles

Roles can be validated by calling `isRole` method.

Validate based on User. 

> **Laravel 5.3** uses `isRole()` instead of `is()`.

> Method is()/isRole() supports comma for AND and pipe as OR operator. Or you can pass operator as a second param.

```php
// laravel 5.3 uses hasRole()
$user = User::first();
$user->isRole('administrator');
$user->isRoleAdministrator();	// using method
$user->isRole('administrator|moderator');

// laravel < 5.3
$user = User::first();
$user->is('administrator');
$user->isAdministrator();	// using method

// using pipe as OR operator
// any one role allowed will result to true.
$user->is('administrator|moderator');

// using comma as AND operator
// all roles defined must be allowed to result true.
$user->is('administrator,moderator');

// or pass second param as operator
$user->is(array('administrator', 'moderator'), 'or');
```

#### Validate Permissions

Permissions can be validated by calling `hasPermission` method.

Validate based on Role. 

> Method hasPermission() supports comma for AND and pipe as OR operator. Or you can pass operator as a second param.

```php
$admin = Role::first();	// administrator
$admin->hasPermission('view.user');
$admin->hasPermissionViewUser();	// using method.

// by an array
$admin->hasPermission(array('view.user', 'edit.user'));

// by an array with or operator
$admin->hasPermission(array('view.user', 'edit.user'), 'or');

// using pipe as OR operator
// any allowed permission will result to true.
$admin->hasPermission('view.user|edit.user|view.admin|delete.admin');

// using comma as AND operator
// all permissions defined must be allowed to result true.
$admin->hasPermission('view.user,edit.user,view.admin,delete.admin');
```

> Validate based on User

```php
$user = User::first();
$user->hasPermission('delete.user');
$user->hasPermissionDeleteUser();	// using method
```
