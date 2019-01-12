# Installation using github

### Step 1:

Clone Repository

`git clone <repo link>`
### Step 2:
`cd <project folder name>`

`cp .env.example .env` _[or]_ `copy .env.example .env` 

and enter necessary configurations including database detail

### Step 3:
Install Plugins required by application using Package Manager

`composer install`

### Step 4:
`php artisan key:generate`

### Step 5:
Create Database and run migration

`create database <Database Name>;`

`php artisan migrate`

### Step 6:
Create Symlinks to storage folder

`php artisan storage:link`

### Step 7:
Create Public & Private keys for API

`php artisan passport:install`

### Step 8:
Application ready for use

`php artisan serve` _[or]_ `php artisan serve --host=some.other.domain --port=8001`