## Documentation

#### Table of contents
***

* [Installation](https://github.com/kodeine/laravel-acl/wiki/Installation)
* Working With ACL
    * [Create Roles](https://github.com/kodeine/laravel-acl/wiki/Create-Roles)
        * Assign Roles To User
        * Revoke Roles From User
        * Sync Roles To User
        * Revoke All User Roles
    * [Create Permissions](https://github.com/kodeine/laravel-acl/wiki/Create-Permissions)
        * Assign Permissions to Role
        * Revoke Permissions from Role
        * Sync Role Permissions
        * Revoke All Permissions From a Role
    * [Create User Permissions](https://github.com/kodeine/laravel-acl/wiki/Create-User-Permissions)
        * User permissions work same way as role permissions except the fact user permissions override the assigned role permissions.
    * [Permissions Inheritance](https://github.com/kodeine/laravel-acl/wiki/Permissions-Inheritance)
        * You can bind multiple permissions together so they inherit ones permission. For example, if you have one main permission which has create, read, write, delete all set to true. You can create sub permission with only delete set to false and make it inherit remaining permissions from main.
    * [Get Role Permissions](https://github.com/kodeine/laravel-acl/wiki/Get-Permissions)
    * [Get User Permissions](https://github.com/kodeine/laravel-acl/wiki/Get-Permissions)
    * [Validate Permissions and Roles](https://github.com/kodeine/laravel-acl/wiki/Validate-Permissions-and-Roles)
        * Validate Roles
        * Validate Permissions
    * Blade
        * [Template Extensions](https://github.com/kodeine/laravel-acl/wiki/Blade-Extensions)
    * Middleware
        * [Protect Routes](https://github.com/kodeine/laravel-acl/wiki/Protect-Routes)