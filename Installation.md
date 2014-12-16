*CAUTION: SCAM is not ready to be used in production environments, especially not in security-critical environments like the Darknet. Some features are missing (see [[ToDo|Installation#todo]]), the Bitcoin integration was only tested using testnet (although it should work fine since there is no testnet-specific code) and further precautions should be taken when using the application productive:*

# Production environments
## LAMP
We recommend to run SCAM on a LAMP stack:
* Use a hardened **Linux** distribution of your choice
* Use a stable **Apache** (i.e. 2.2) from the distribution's package manager, disable all modules except PHP and upgrade the packages automatically (i.e. using nightly cron) to not have to worry about security issues on this level. [Configure it securely!](http://httpd.apache.org/docs/2.2/misc/security_tips.html)
* Since we use a stripped down version of PHP, you should avoid use the PHP version of the distribution.
Use ***phpbrew*** to compile the packages (on a different system, you wouldn't want compilers on your production system), secure the configuration, watch the PHP security list and upgrade promptly!
* Pre-package the application on a different system and copy the package to the productive system, so you don't have to install the composer requirements on your productive host.
* [Secure your MySQL installation](http://dev.mysql.com/doc/refman/5.0/en/mysql-secure-installation.html)

## ImageMagick
Run as different user

## PGP
Concurrency

## Tor & VPN

## Bitcoin daemon

# ToDo
* Bitcoind alert
* PGP-Auth
* Commissions & setup fees
* Payout-Addresses
* Multiple admin accounts