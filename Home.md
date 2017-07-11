[[https://github.com/Kount/Kount.github.io/blob/master/img/logo.png]]    

[![Build Status](https://travis-ci.org/Kount/kount-ris-php-sdk.svg?branch=master)](https://travis-ci.org/preslav-anev/test-ris-php-sdk)

**Welcome to the Kount RIS PHP SDK wiki!**

In this wiki, we will talk about installing, checking out samples, setting up different configurations, and more advanced settings in our SDK. This documentation is specific to SDK uses only.

Our **Kount-PHP-SDK Page** includes all documentation related to PHP SDK. Everything from SDK Wiki, to Sample Codes, to Releases. Here are a few quick links to get you there faster.

## Important Prerequisite
For a complete Kount integration you will need to include the Device Data Collector as well as the RIS post.  It's recommended that you code for the Device Data Collector first.  More information can be found [here](https://support.kount.com/Developer_Resources/Getting_Started/Technical_Specification_Guide_r._January_2016_-_v_6.4.5?origin=deflection#Device_Data_Requirements) sections 1-4. 

## First Step

- [[ Installing the SDK  | Installation ]]

## Latest Updates
- Version 6.5.1, 06/23/2017
   - Added a custom http header to the RIS call.
   - Integrated the full list of payment types into the sdk. [Full list here.](https://api.test.kount.net/rpc/support/payments.html)
   - Added option for client-side metrics and thus improved the overall logging.

- Version 6.5.0, 05/29/2017
   - SALT phrase configurable as a settings variable
- Version 6.4.2, 04/07/2017
   - Downgrading phpunit version in composer.json from 5.7 to 4.8. PHP 5.5.9 isn't supported with newer versions of 
     phpunit.
- Version 6.4.1, 03/31/2017
   - Removing usage of visibility modifiers in test classes - not supported with older versions of php.
- Version 6.4.0, 03/31/2017
   - New requirement for PHP - 5.5 or newer.
   - Secure communication between client and server now using TLS v1.2 and TLS v1.1
   - Added Composer for package management, unit and integration tests, generating documentation,
     also a release.sh script for release a new version and creating .zip(will be automated in the near future).
   - General source code improvements and modernization.
   - General phpdoc enhancements.

## Quick Links
- Link here //TODO

## Other Kount RIS SDK implementations
Kount gives developers the ability to use the SDK on various platforms and different programming languages. Currently, alongside Java, .NET and PHP are supported.
* [[.NET source code repository and wiki|https://github.com/Kount/kount-ris-dotnet-sdk]]
* [[ Java source code repository and wiki|https://github.com/Kount/kount-ris-java-sdk]]

An [[SDK version for Python|https://github.com/Kount/kount-ris-python-sdk]] (2.7 and 3+) is still under development.
