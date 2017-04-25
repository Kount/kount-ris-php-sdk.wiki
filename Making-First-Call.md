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
##### The value of each of these keys needs to be populated and saved. They will rarely change.

- MERCHANT_ID: The merchant id from Kount.
- URL: The sandbox testing or production URL from Kount.
- LOGGER: Specifies which logger to use: SIMPLE or NOP. The SIMPLE logger writes messages to a specific file. NOP, the 
  default logger, silently discards all logging.
- SIMPLE_LOG_LEVEL: If SIMPLE logging is enabled, this lists logging levels in order of decreasing severity: FATAL, ERROR, 
  WARN, INFO, and DEBUG.
- SIMPLE_LOG_FILE: If SIMPLE logging is enabled, this provides the name of the log file.
- SIMPLE_LOG_PATH: If SIMPLE logging is enabled, this provides the full path to the location of the directory containing 
  the logging file. The directory must already have been created.
- PEM_CERTIFICATE: Full path name of the file containing PEM formatted certificate.
- PEM_KEY_FILE: Full path name of the file containing private SSL key.
- PEM_PASS_PHRASE: Secret passphrase required to use private SSL key.
- API_KEY: API authentication token. Use in favor of deprecated certificates for authentication.

3. Example usage.
Once settings.ini file is in place, proceed with the following.

3.1. Wrap the code inside of a try-catch block.
3.2. Create a Kount_Ris_Request_Inquiry object or Kount_Ris_Request_Update object depending on if you are sending an 
     initial request or updating a previous transaction.
3.3. Call the setters required for the inquiry or update mode (Q is the default for inquiries and U is the default for 
     updates).
3.4  Call getResponse() on the inquiry or update object. A populated Kount.Ris.Response object will be returned. The 
     Kount_Ris_Response object has many getters for using the RIS data.
