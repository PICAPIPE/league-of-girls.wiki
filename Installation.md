# Installation

## General information
Due to the fact, that the LOG-Application is based on Laravel 5.6 please make sure your webserver fullfill the requirement of ([Laravel](https://laravel.com/docs/5.6))

## Step 1
Download the repository and upload it to your server. And than run the following two statements in the main folder. 

[Composer](https://getcomposer.org/):
```
composer update
```
and

[NodeJs](https://nodejs.org/en/)
```
npm install
```
## Step 2
Make sure the .env file in the main directory of the application exists and contains at least the following information.

```
ADMIN_EMAIL='EMAIL OF ADMIN'
ADMIN_PW='PASSWORD OF ADMIN'

DB_CONNECTION=mysql
DB_HOST=localhost
DB_DATABASE=dbname
DB_USERNAME=root
DB_PASSWORD=root
```
## Step 3
Generate an application secret

```
php artisan key:generate
``` 
and make sure the key was added to the .env file.
This application is using JWT as Authentication solution, so we also need to create a JWT-Secret. You can do that by using the following command:

```
php artisan jwt:secret
``` 

## Step 4
Run the database migrations 

```
php artisan migrate
```

## Step 5
This application comes with some automatic seeding scripts (e.g administration account, games, etc.)
To make use of this, please run the following command.

```
php artisan db:seeder
``` 