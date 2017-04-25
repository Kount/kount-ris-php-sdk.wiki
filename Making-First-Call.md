Once you have completed the [[Installation]], we could make the first call. To write an app that uses the SDK, we will create our first PHP script that will store a Credit Card in our Vault.

## Instructions
1. Autoload the SDK Package. This will include all files and classes to your autoloader. This SDK provides an `spl_autoload_register()` compatible class loader which reduces the need for fragile relative path based `require` directives within the SDK itself. This autoloader is enabled by including the src/autoload.php script in your code.

```php
<?php
// 1. Autoload the SDK Package. This will include all the files and classes to your autoloader
// Used for composer based installation
require __DIR__  . '/path/to/sdk/src/autoload.php';
```

2. Provide proper configuration settings.
The file settings.ini contains basic configuration for the Kount RIS PHP SDK.
Please make sure to set all the values appropriately before attempting to make
a RIS request. The file is located in the zip SDK package hierarchy at the
following path:

```php
 sdkphp/
   --src/
      --settings.ini
```

##### Set the following keys to the desired values:

```php
  MERCHANT_ID=
  URL=
  LOGGER=
  SIMPLE_LOG_LEVEL=
  SIMPLE_LOG_FILE=
  SIMPLE_LOG_PATH=
  PEM_CERTIFICATE=
  PEM_KEY_FILE=
  PEM_PASS_PHRASE=
```



