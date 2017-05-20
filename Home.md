Welcome to the foreignlifeDev wiki!

## IDE-Helper for PhpStorm

- We use - https://github.com/barryvdh/laravel-ide-helper 

If it doesn't work run command below

```
php artisan ide-helper:generate
```
Note: bootstrap/compiled.php has to be cleared first, so run php artisan clear-compiled before generating (and php artisan optimize after).

## Testing 
  - For stable development we have to implement unit testing. All default envirements are set properly 
    So just run command below

```
phpunit
``` 

## Travis 
  - We set all environment for Travis, So when we push we can see all status! cool! 



