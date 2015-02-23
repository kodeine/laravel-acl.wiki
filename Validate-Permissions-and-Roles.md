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

> Validate based on a Role

```php
$admin = Role::first();	// administrator
$admin->can('view.user');
$admin->canViewUser();	// using method.

// by an array
$admin->can(array('view.user', 'edit.user'));

// multiple validations by comma, pipe separated
$admin->can('view.user, edit.user, view.admin, delete.admin');
```

> Validate based on User

```php
$user = User::first();
$user->can('delete.user');
$user->canDeleteUser();	// using method
```
