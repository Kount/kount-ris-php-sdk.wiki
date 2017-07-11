### Provide proper configuration settings
The file settings.ini contains basic configuration for the Kount RIS PHP SDK.
Please make sure to set all the values appropriately before attempting to make
a RIS request. The file is located in the zip SDK package hierarchy at the
following path:

```php
 kount-ris-php-sdk/
   --src/
      --settings.ini
```

##### Set the following keys to the desired values:

```php
  MERCHANT_ID = 6-digit integer, referenced as MERCHANT_ID in code snippets
  URL = URL for RIS calls
  SITE ID = SITE_ID
  API_KEY = a JWT key used for authentication, in favor of the deprecated certificates
  SALT_PHRASE = hashing salt phrase used to encrypt sensitive data
```

### Custom Settings
You can also opt for custom configuration. That ca 

## Next Step
- [[ Example Usage ]]