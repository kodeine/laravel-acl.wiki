
## Protecting Routes using middleware

Protecting routes is easy using middleware.

#### Params definitions.
* validate if user has a role, `['is' => 'administrator']`
* validate if user has permissions, `['can' => 'view.admin, update.user']`
* protect controller methods, `['protect_alias' => 'user']`, will use permission alias of `user` and will protect crud methods depending on the permissions of that alias.

    For example, if user has permission to view but not update. It will allow HTTP GET method but not PUT.
if you need to provide your own controller methods to protect you have to define them as an array.

    ```php
['protect_alias' => 'user',
'protect_methods' => [
        'create' => ['someMethod', 'anotherMethod'],
        'read'   => ['readMethod', 'showMethod'],
        'view'   => ['readMethod', 'showMethod'], // its same as read.
        'update' => ['editMethod'],
        'delete' => ['destroyMethod']
]];
```

#### Protect route group
