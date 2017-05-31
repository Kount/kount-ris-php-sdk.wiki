[**composer**](https://getcomposer.org/) is the recommended way to install the SDK. Alternatively, if you prefer not to use Composer, but want to install our SDK, you can do so by [[ doing a direct download | Installation-Direct-Download ]]

## Instructions
Instructions on how to install Kount PHP SDK with Composer.

1. Download [Composer](https://getcomposer.org/download/) if not already installed.
2. Go to your project directory. If you do not have one, just create a directory and `cd` in.

    ```sh
    $ mkdir project
    $ cd project
    ```

3. Execute **"composer require kount/kount-ris-php-sdk:*"** on command line. Replace composer with composer.phar if required. It should show something like this:
```php
$ composer require kount/kount-ris-php-sdk
# Output: 
Using version ^6.5 for kount/kount-ris-php-sdk
./composer.json has been created
Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 1 install, 0 updates, 0 removals
  - Installing kount/kount-ris-php-sdk (6.5.0) Downloading: 100%
Writing lock file
Generating autoload files

```
4. This is how your directory structure would look like. That's it. You have Kount PHP SDK installed.
[[ images/Composer-structure_fixed.png ]]
---
## Next Step
- [[Direct Download Installation| Installation-Direct-Download]]