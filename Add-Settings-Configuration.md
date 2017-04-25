### Provide proper configuration settings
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
  MERCHANT_ID= "999666"
  URL= "https://risk.test.kount.net"
  LOGGER="SIMPLE"
  SIMPLE_LOG_LEVEL="DEBUG"
  SIMPLE_LOG_FILE="Kount-Ris-PHP.log"
  SIMPLE_LOG_PATH="C:\logs"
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

## Next Step
- [[ Example Usage ]]