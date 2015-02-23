#### Sync Role(s) To User

You can pass an array of role objects,ids or slugs to sync them to a user.

```php
$user->syncRoles([1,2,3]);
$user->syncRoles('administrator, moderator');
$user->syncRoles((array($roleAdmin, $roleModerator));
```

> **Note:** The system will throw an exception if role does not exists.
