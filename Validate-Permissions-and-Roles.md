## Validate Permissions and Roles.

#### Validate Roles

Roles can be validated by calling `is` method.

> Validate based on User

```php
$user = User::first();
$user->is('administrator');
$user->isAdministrator();	// using method
```

#### Validate Permissions

Permissions can be validated by calling `can` method.

> Permissions in can() supports comma for AND and pipe as OR operator. Or you can pass operator as a second param.

```php
$admin = Role::first();	// administrator
$admin->can('view.user');
$admin->canViewUser();	// using method.

// by an array
$admin->can(array('view.user', 'edit.user'));

// by an array with or operator
$admin->can(array('view.user', 'edit.user'), 'or');

// using pipe as OR operator
// any allowed permission will result to true.
$admin->can('view.user|edit.user|view.admin|delete.admin');

// using comma as AND operator
// all permissions defined must be allowed to result true.
$admin->can('view.user,edit.user,view.admin,delete.admin');
```

> Validate based on User

```php
$user = User::first();
$user->can('delete.user');
$user->canDeleteUser();	// using method
```
