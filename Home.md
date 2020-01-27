Welcome to the api-gateway wiki!

API Gateway enables microservice architecture in the API Resources. The Gateway acts as an access point for accessing different resources instead of having different links for different APIs. By also implementing the gateway, API Resouces doesn't need to problem about security, and response type.

## Installation
### Prerequisite
Before proceeding to installation, you must install [PHP Composer](https://getcomposer.org/)

Also make sure to copy env_example and rename it to .env. Then change the database configuration. Note: if you dont find the env_example, it is probably hidden by your IDE because it has no extension

Before installing, make sure to clone the submodules
`git submodule update --init --recursive`

This project uses Laravel framework. Follow the steps for the basic installation:
1. composer install
2. composer dump-autoload
3. composer update
4. php artisan key:generate
6. php artisan vendor:publish --provider="Barryvdh\Cors\ServiceProvider"
7. php artisan jwt:secret
5. php artisan config:cache
6. php artisan migrate
7. php artisan db:seed

To update sumodule use the following command:
`git pull --recurse-submodules`
