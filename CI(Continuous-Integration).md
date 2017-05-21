### CI and code management 
  For stable development we use phpUnit Testing, Travis CI and Coveralls 
 - php v7.0+, requirements
 - phpunit v5.6.0
 - php-coveralls v1.0.1
 - php Xdebug extension v2.5.0+



## Travis setting

1. .env.travis
```
APP_ENV=tests
APP_KEY=

DB_CONNECTION=tests
DB_TEST_USERNAME=root
DB_TEST_PASSWORD=

CACHE_DRIVER=array
SESSION_DRIVER=array
QUEUE_DRIVER=sync
```

1. database.php
```
'tests' => [
            'driver'    => 'mysql',
            'host'      => env('DB_TEST_HOST', '127.0.0.1'),
            'port'      => env('DB_TEST_PORT', '3306'),
            'database'  => env('DB_TEST_DATABASE', 'tests'),
            'username'  => env('DB_TEST_USERNAME', 'homestead'),
            'password'  => env('DB_TEST_PASSWORD', 'secret'),
            'charset'   => 'utf8',
            'collation' => 'utf8_unicode_ci',
            'prefix'    => '',
            'strict'    => false,
            'engine' => null,
        ],
```
2. .travis.yml
```
language: php

php:
  - 7.0
  - 7.1

before_script:
  - cp .env.travis .env
  - mysql -e 'create database tests;'
  - composer self-update
  - composer install --no-interaction
  - php artisan key:generate
  - php artisan migrate --database tests

script:
  - vendor/bin/phpunit
```