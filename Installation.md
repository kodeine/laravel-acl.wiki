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


#### Middleware Setup
Add the following to your `app/Kernel.php`

```php
    protected $routeMiddleware = [
        ....
        'acl'        => 'App\Http\Middleware\HasPermission',
    ];
```

#### Model Setup

Next, add the `HasRole` trait to your User model:

```php
use Kodeine\Acl\HasRole;

class User extends Model implements AuthenticatableContract, CanResetPasswordContract
{
    use Authenticatable, CanResetPassword, HasRole;
}
```