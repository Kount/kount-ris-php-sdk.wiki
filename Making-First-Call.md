Once you have completed the [[Installation]], we could make the first call. To write an app that uses the SDK, we will create our first PHP script that will store a Credit Card in our Vault.

## Instructions
### Autoload the SDK Package.
This will include all files and classes to your autoloader. This SDK provides an `spl_autoload_register()` compatible class loader which reduces the need for fragile relative path based `require` directives within the SDK itself. This autoloader is enabled by including the src/autoload.php script in your code.

```php
<?php
// 1. Autoload the SDK Package. This will include all the files and classes to your autoloader
// Used for composer based installation
require __DIR__  . '/path/to/sdk/src/autoload.php';
```

### Provide proper configuration settings.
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

### Example usage.
Once settings.ini file is in place, proceed with the following.
1. Wrap the code inside of a try-catch block.
2. Create a Kount_Ris_Request_Inquiry object or Kount_Ris_Request_Update object depending on if you are sending an initial 
   request or updating a previous transaction.
3. Call the setters required for the inquiry or update mode (Q is the default for inquiries and U is the default for 
   updates).
4. Call getResponse() on the inquiry or update object. A populated Kount.Ris.Response object will be returned. The 
   Kount_Ris_Response object has many getters for using the RIS data.

Once a successful inquiry is made, incorporate as many additional setters to the object as are available before calling getResponse(). The more data provided in the object, the more accurate the risk assessment.
 
The following is sample code that illustrates these steps:
```php
  <?php

   // RIS request --- requires curl support enabled in PHP
   // php_mbstring support enabled in your php.ini file

  include 'Kount/Ris/Request/Inquiry.php';

  // Minimal RIS inquiry example:
  try {
    $inquiry = new Kount_Ris_Request_Inquiry();

    $inquiry->setSessionId('fakesessionid');
    // Go to the API_ENDPOINT https://api.kount.net/rpc/support/payments.html to see the
    // current list of accepted payment types
    // Send a credit card payment
    $inquiry->setPayment('CARD', '4111111111111111');
    //
    // The following examples are deprecated and the above example should be preferred.
    // credit card payment $inquiry->setCardPayment('4111111111111111');
    // PayPal payment: $inquiry->setPaypalPayment("testingpaypal111111");
    // check payment: $inquiry->setCheckPayment("123456789");
    // Google payment: $inquiry->setGooglePayment("123456789012345");
    // BillMeLater payment: $inquiry->setBillMeLaterPayment("1234567890123456");
    // no payment (for example, a trial sign up): $inquiry->setNoPayment();
    $inquiry->setTotal(500);
    $inquiry->setEmail('test@kount.com');
    $inquiry->setIpAddress('192.168.0.21');
    $inquiry->setMack('Y');
    $inquiry->setWebsite("SITE-1");
    $cart = array();
    $cart[] = new Kount_Ris_Data_CartItem("TV", "LZG-123", "32-inch LCD", 1, 129999);
    $inquiry->setCart($cart);
    $inquiry->setAuth('A');
    // Setting user defined fields example
    $inquiry->setUserDefinedField("label", "value");

    // additional optional setters...

    $inquiry->setDateOfBirth("YYYY-MM-DD");
    // setGender value can be either "M" or "F"
    $inquiry->setGender("M");

    $response = $inquiry->getResponse();
    // optional getter
    $warnings = $response->getWarnings();

    print $response;

    $score = $response->getScore();
    $auto = $response->getAuto();


  } catch (Exception $e) {
    print_r($e);
    // handle exception
  }

  // Minimal RIS update example:
  try {
    $update = new Kount_Ris_Request_Update();
    $update->setSessionId('fakesessionid');
    $update->setTransactionId($response->getTransactionId());
    $update->setMack('Y');
    $update->setAuth('A');
    // additional optional setters...

    $response = $update->getResponse();

    print $response;

    $score = $response->getScore();
    $auto = $response->getAuto();
    // additional getters etc...
  } catch (Exception $e) {
    print $e;
    // handle exception
  }
```

