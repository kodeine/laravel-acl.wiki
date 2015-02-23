#### Get Role Permissions

Get permissions assigned to a role.

```php
$roleAdmin = Role::first();
$roleAdmin->getPermissions();
```

#### Get User Permissions

Get permissions assigned to a user.

```php
$user = User::first();
$user->getPermissions();
```
