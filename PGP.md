
# PGP
The used GnuPG-Library for PHP uses the current user's keyring for its actions. To make sure we always have a pristine keyring, prior to every action a new keyring is created in `sys_get_tempdir()`. Although there is a locking mechanism implemented, it should be tested before for any concurrency issues ([Source](https://github.com/1234max/MultiVendorBitcoinMart/blob/master/app/lib/concurrentPgp.php)).

## Tor hidden service
The application was never tested to serve as a hidden service (although it should work fine). 
Since running a hidden service requires an entirely different set of security mechanisms, only use it as a hidden service if you now what you're doing. Otherwise, it will quickly lower the security of the whole marketplace. 