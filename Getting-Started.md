## Installation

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

## Configuration `mongoldb.php`
- `dsn`, `database` and `paths` fields are mandatory and other fields are optional
- The config file can have multiple connections
```php
<?php

return [

    'default' => 'mongodb',

    'connections' => [
        'mongodb' => [

            /**
             * Mandatory field
             * Database connection string
             */
            'dsn' => env('MONGO_DSN'),

            /**
             * Mandatory field
             * Name of the target database
             */
            'database' => env('MONGO_DATABASE'),

            /**
             * Mandatory field
             * Paths to folders that contains documents
            */
            'paths' => [base_path('app/Services/ODM/Documents')],

            /**
             * Optional
             * By default
             * is used. You can create your own custom repository and define it here.
             * The custom repository should extend to the library's repository.
            */
            'defaultRepository' => Delta4op\Mongodb\Repositories\DocumentRepository::class,

            /**
             * Optional
             * Path to proxies
             */
            'proxies' => [
                'namespace' => 'Proxies',
                'path' => storage_path('proxies'),
                'auto_generate' => env('DOCTRINE_PROXY_AUTOGENERATE', false)
            ],

            /**
             * Optional
             * Path to hydrators
             */
            'hydrators' => [
                'namespace' => 'Hydrators',
                'path' => storage_path('hydrators'),
            ],
        ],
    ],
];
```
