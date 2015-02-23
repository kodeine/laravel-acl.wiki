#### Sync Role Permissions

You can pass an array of role objects,ids or slugs to sync them to a user.

```php
$roleAdmin->syncPermissions([1,2,3]);
$roleAdmin->syncPermissions('user, post');
$roleAdmin->syncPermissions((array($permUser, $permPost));
```

> **Note:** The system will throw an exception if role does not exists.
