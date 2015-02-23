## Installation

#### Composer

Add this to your composer.json file, in the require object:

```javascript
"kodeine/laravel-acl": "dev-master"
```

After that, run composer install to install the package.

#### Migration Table Schema
```php
```
## Configuration


#### Model Setup

Next, add the `HasRole`, `HasPermission` traits to your User model:

```php
use Kodeine\ACL\HasRole;
use Kodeine\ACL\HasPermission;

class User extends Model implements AuthenticatableContract, CanResetPasswordContract
{
    use Authenticatable, CanResetPassword, HasRole, HasPermission;
}
```