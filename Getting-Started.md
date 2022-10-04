# Introduction
This package is a laravel friendly wrapper around [mongodb-odm](https://github.com/doctrine/mongodb-odm) library which provides a PHP object mapping functionality for MongoDB. This package supports having multiple connections and also has a workaround for implementing multi-collection transactions (use with caution).

# Setup
Add repository link in `composer.json`
```json
"repositories": [
    {
        "url": "https://github.com/delta4op/laravel-mongodb",
        "type": "git"
    }
],
```
Run following to install the library
```bash
composer require delta4op/laravel-mongodb
```
Run following to publish the config file `config/mongodb.php`
```bash
php artisan vendor:publish --tag=":laravel-mongodb-config"
```

# Configuration file `mongodb.php`
- `dsn`, `database` and `paths` fields are mandatory and other fields are optional
- The config file can have multiple connections
- View [this](https://github.com/delta4op/laravel-mongodb/wiki/Architecture#configuration-file) for more details on configuration files.
```php
<?php

return [

    'default' => 'db1', // default connection

    'connections' => [
        'db1' => [
            'dsn' => env('MONGO_DSN'), // connection string
            'database' => env('MONGO_DATABASE'), // database name
            'paths' => [base_path('app/Services/ODM/Documents')], // paths to folder that contains document files
        ],
    ],
];
```