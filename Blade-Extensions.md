# Blade Template Extensions

Blade helper extension lets you write a little less code and is more elegant.

```php
@role('admin|moderator') // @if(Auth::check() && Auth::user()->is('admin|moderator'))
    // content allowed for admin's only
@endrole

@permission('create.user|edit.user') // @if(Auth::check() && Auth::user()->can('create.user|edit.user''))
    // content if user can edit or create users.
@endpermission
```