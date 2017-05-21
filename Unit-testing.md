## Unit testing
  - Unit testing is not an option, but we have to do for stable software 
    So when you add new or adjust functions, please test and show if it's working as expected. 

  - First check Laravel official document 
  - You can see our unit testing status with coverage status: {url}/code-coverage


## How to do
 - When you add any new function or edit, please add unit testing as well. 
 - You can check sample test on /tests/app/Http/Controllers/QuestionControllerTest.php



## Sinbie's test environment setting 
 - Even though we are using Homestead latest version it doesn't means automatically we can use it, 
   we need to configure some extra stuff, first of all coverage need x-debug extension. check more detail below

 1) How to check if xdebug is set properly on your server? 
    - Run **php -v** if you can see xdebug ,it means all good on your console envirement. 
 
 2) Set x-debug if you don't have proper set on CLI 

    - A) Set x-debug on php.ini on CLI 
      - sudo ln -sf /etc/php/mods-available/xdebug.ini /etc/php/7.1/cli/conf.d/20-xdebug.ini 

    - B) Clean cache 
       - php artisan config:clear

    - C) Set phpunit.xml 
      - add lines below 
     ```
        <logging>
           <log type="coverage-html" target="./public/code-coverage" charset="UTF-8"
                yui="true" highlight="true"
                lowUpperBound="50" highLowerBound="80" />
        </logging>
     ```

    - D) Test 
       - run command below
     ```
        phpunit 
     ```







