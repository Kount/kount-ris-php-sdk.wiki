Once you have completed the [[Installation]], we could make the first call. To write an app that uses the SDK, we will create our first PHP script that will store a Credit Card in our Vault.

## Instructions

### Install SDK's dependencies.
Before including the Kount php sdk to your app you need to install it's dependencies.  
* **Using direct download**  
   Once you've download and saved the php sdk in a folder in your app's directory, you need to access it's root directory(where the composer.json file is located) and  
   run the following command:
   ```php
      $ cd your-folder
      // this folder should contain the php sdk
      $ composer install
   ```
* **Using Composer installation**       
   The process using composer installation is pretty much the same, you execute the same command, the only difference is 
   the folder you need to be in to execute the command.  
   ```php
      $ cd project 
      //This is your project already containing the php sdk installed with composer.
      //Here you'll have a vendor folder.
      $ cd vendor
      $ cd kount
      $ cd kount-ris-php-sdk
      $ composer install
   ```
 
### Autoload the SDK Package.
This will include all files and classes to your autoloader. This SDK provides an `spl_autoload_register()` compatible class loader which reduces the need for fragile relative path based `require` directives within the SDK itself. This autoloader is enabled by including the src/autoload.php script in your code.

```php
<?php
// 1. Autoload the SDK Package. This will include all the files and classes to your autoloader
// Used for composer based installation
require_once '/path/to/sdk/autoload.php';

// Use below for direct download installation
// require __DIR__  . '/path-to-Kount-PHP-SDK/src/Kount/autoload.php';
```

## Next Step
- [[Add Settings Configuration]]
