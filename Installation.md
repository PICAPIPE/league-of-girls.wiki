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
## Step 2: Basic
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
## Step 3: Secrets
Generate an application secret

```
php artisan key:generate
``` 
and make sure the key was added to the .env file.
This application is using JWT as Authentication solution, so we also need to create a JWT-Secret. You can do that by using the following command:

```
php artisan jwt:secret
``` 

## Step 4: Migrations
Run the database migrations 

```
php artisan migrate
```

## Step 5: Database seeding
This application comes with some automatic seeding scripts (e.g administration account, games, etc.)
To make use of this, please run the following command.

```
php artisan db:seeder
``` 

## Step 6: Schedule
This application depends on the build in schedule functionality of laravel. That means you should be aware of that if you want to use the automatic functions. Further information on the larvael schedule setup you can fine [here](https://laravel.com/docs/5.6/scheduling).

## Step 7: Laravel-Echo
The chat functions from LOG will need Laravel-Echo, so make sure you follow the installation instructions of [Laravel-Echo](https://laravel.com/docs/5.6/broadcasting) carefully.

## Step 8: "Build"

For developing and debugging:
```
npm run dev
``` 

For production:
```
npm run prod
``` 