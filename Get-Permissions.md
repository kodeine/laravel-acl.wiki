#### Get Role Permissions

Get permissions assigned to a role.

```php
$roleAdmin = Role::first();
$roleAdmin->getPermissions();
```

#### Get User Permissions

Get permissions assigned to a user. An array of key value pairs are returned having user permissions along with its role permissions. Of course user permissions override role ones.

```php
$user = User::first();
$user->getPermissions();
```

