[[https://github.com/Kount/Kount.github.io/blob/master/img/logo.png]]  

If you want to run the tests in tests directory in the root of the PHP-SDK, there a few steps you need to take.

1. You need to have [Composer](https://getcomposer.org/) installed.
2. Then run 'composer install' command in the root directory of the PHP-SDK, where the composer.json is located. This will create the vendor folder and in it you will have all of the packages listed in composer.json, currently phpdocumentor, phpunit with their respective versions.
```php
  composer install
```
3. You need the [phpunit](https://phpunit.de/) framework in order to execute the tests. If you want to execute the integration tests, you can do that  with the following command, that will execute only the tests found in "path-to-php-sdk/sdkphp/tests/Kount/Ris/integration":  
```php
  phpunit --configuration phpunit.integration.xml  
```
If you want to execute other tests you can use the other phpunit configuration file found in the root directory. 
```php 
  phpunit --configuration phpunit.xml
```

The two commands above are to be executed like that only when phpunit is added to your system PATH and it's available globally on your machine.

If you don't want to bother with doing that, here is how to run tests without having phpunit globally accessable: 

``` php

vendor/bin/phpunit --configuration phpunit.integration.xml  

```

---
## Next Step
- [[Generating Documentation | Generating-Documentation]]
