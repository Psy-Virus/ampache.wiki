## Ask people for help

* IRC: #ampache on chat.freenode.net

## Ask Ampache for help

### Enable Logging

Ampache has extensive logging that is disabled in the default configuration, but is very helpful when you encounter issues.

To set up logging, you should modify three variables in config/ampache.cfg.php:

    debug = "true"
    debug_level = 5
    log_path = /var/log/ampache

The directory specified by log_path must already exist and be writable by PHP; Ampache will not attempt to create the directory.

### Check test.php

Ampache will redirect to test.php for certain fatal environment errors, but you can also check it manually.  The specific URL will vary depending on your installation, e.g. http://localhost/ampache/test.php or http://ampache.flowerysong.com:8088/test.php