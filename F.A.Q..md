### command to echo laravel version
`php artisan --version`

### publishing the configuration script using the command line
`php artisan vendor:publish`

### Include library from node_modules
Step 1: In the **webpack.mix.js**

    mix.scripts([
        'node_modules/bootstrap/dist/js/bootstrap.js',
        'node_modules/selectize/dist/js/selectize.js'
    ],  'public/js/app.js')
    .styles([
        'node_modules/bootstrap/dist/css/bootstrap.css',
        'node_modules/selectize/dist/css/selectize.css',
        'resources/assets/css/app.css'
    ],  'public/css/app.css');
Step 2: `npm run dev` [OR] `npm run prod` [OR] `npm run watch`

Step 3: **Import** in the view

    <link rel="stylesheet" href="{{asset('css/app.css')}}">
    <script src="{{asset('js/app.js')}}"></script>

_Source: https://stackoverflow.com/a/51988774_

### Seeding
`php artisan make:seeder UsersTableSeeder`

`php artisan make:factory UsersFactory --model=User`

`php artisan db:seed`

`php artisan db:seed --class=UsersTableSeeder`

`php artisan migrate:refresh --seed`