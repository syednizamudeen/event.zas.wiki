# Create Project
`composer create-project --prefer-dist laravel/laravel event.zas`

_via Composer_

# Create Controller
`php artisan make:controller PagesController --resource`

# Create Model
`php artisan make:model Page -m`
* `-m`, `--migration` Create a new migration file for the model.
* `-c`, `--controller` Create a new controller for the model.
* `-r`, `--resource` Indicates if the generated controller should be a resource controller
* `--help` you can see all the available options

`php artisan make:model Model/Page -a`       
_Note: creates Controller, Model, Factory & Migration_

# Create Blank Migration
`php artisan make:migration create_users_table`

# Run Migration
`php artisan migrate`

# Show list of available routes
`php artisan route:list`

# Create Authentication
`php artisan make:auth`

# Using Composer

For first time

`$ composer install`

Install Specific Version of Package

`$ composer require <package dir>/<package name>:0.0.*`

Check for Updates and Install

`$ composer update`

Uninstall / Remove package

`$ composer remove <package dir>/<package name>`

_You can also modify your `composer.json` to get rid of what you don't want and run `composer update`_

# Setup Role to user When you don't have GUI

### using artisan and run below commands

`$ php artisan permission:create-role super-admin web`

`$ php artisan permission:create-role admin web`

`$ php artisan permission:create-role visitor web`

`$ php artisan permission:create-role vendor web`

`$ php artisan permission:create-permission "Administer roles & permissions" web`

`$ php artisan permission:create-permission "view services" web`

`$ php artisan permission:create-permission "edit services" web`

`$ php artisan permission:create-permission "add services" web`

`$ php artisan permission:create-permission "delete services" web`

`$ php artisan tinker`

`>>> $user = \App\User::find(5);`

`>>> $user->assignRole('super-admin');`

`>>> $user->givePermissionTo('Administer roles & permissions', 'view services','edit services','add services','delete services');`

`>>>exit`

***

# In case `env` always returns null

Laravel cache your configuration files so the execution become faster. So everytime when you change the configuration files on server, you should clear the cache.
You should clear your configuration cache by executing following commands in the same order

`php artisan config:cache`

`php artisan config:clear`

# Access Permission Issue like Settings saved in DB but allowing user to access link

If you manipulate permission/role data directly in the database, then you will not see the changes reflected in the application unless you manually reset the cache.

`php artisan cache:forget spatie.permission.cache`