# PHP
Building a dark net web application requires higher security measures than usual web applications: You are exposed to various kinds of (powerful) attackers that operate outside legal jurisdiction.

For this reason, reusing known components (i.e. web frameworks or parts thereof) is not a good idea: 
With their big codebase, they show security vulnerabilites [sooner](http://www.cvedetails.com/vulnerability-list/vendor_id-12043/product_id-22568/Rubyonrails-Ruby-On-Rails.html) [or](http://www.cvedetails.com/vulnerability-list/vendor_id-11981/product_id-22402/Sensiolabs-Symfony.html) [later](http://www.cvedetails.com/vulnerability-list/vendor_id-45/product_id-19496/Apache-Myfaces.html). 

For SCAM, we avoided third-party frameworks and built the application from scratch, considering the following options:

* Dynamic languages like **Ruby** would be a good choice concerning productivity and language features, but [show vulnerabilites on a regular basis](https://www.ruby-lang.org/de/security/)
* Programming a web application in **C** from scratch could be a silver bullet, since we'd have control over every single bit of the application and wouldn't rely on third parties. But this has some disadvantages:
    * Writing a web application framework in C would require a lot of work: It provides none of the mechanisms for web (HTTP library, server, templating language etc.) which must be written from scratch or reused (and then you lose the 'no external libraries' advantage)
    * Buffer overflows are an additional security risk
* So we decided to use a stripped-down **PHP-core** instead of C: 
    * By using only the language core and needed extensions, we minimize the attack surface and risk for vulnerabilites in those external parts
    * As a language born for the web, we get stable HTTP libraries, a template language and strong tooling support
    * The **LAMP** is a stable and thousand times security-proven way to run the code in production
    * PHP has a big community which helps in the adoption of SCAM as an open source project

## App structure (MVC)
The foundation of SCAM is our tiny, secure MVC framework. It is heavily inspired by programming techniques found in cutting-edge web frameworks like Ruby on Rails/Symfony.

Core and entry point of the application is our [App class](https://github.com/MatthiasWinzeler/scam/blob/master/app/lib/app.php):
* Opens the database connection
* Checks the URL parameters to a whitelist of routes (controller / action pairs)
* Dispatches to the controller, runs the action & handles errors

### Controller
The controllers contain the business logic by using the Model and render a PHP template:
[![UML diagram of SCAM controller classes](https://github.com/MatthiasWinzeler/scam/wiki/images/controller-diagram.png)](https://github.com/MatthiasWinzeler/scam/wiki/images/controller-diagram.png)

See [Controller class](https://github.com/MatthiasWinzeler/scam/blob/master/app/lib/controller.php) for further documentation.

### Model
[![UML diagram of SCAM model classes](https://github.com/MatthiasWinzeler/scam/wiki/images/model-diagram.png)](https://github.com/MatthiasWinzeler/scam/wiki/images/model-diagram.png)

Each model subclass corresponds to a database table and contains methods to work in an OOP-manner with the database entries. Database access happens via PDO (Prepared Statements only) and only work with MySQL, since we use some custom functions (RAND, Hashing).

See [Model class](https://github.com/MatthiasWinzeler/scam/blob/master/app/lib/model.php) for further documentation.

### View
[Views](https://github.com/MatthiasWinzeler/scam/tree/master/app/views) are plain old PHP templates (we avoided using a template language to minimize the attack surface) that are rendered by the controller and receive a small set of variables.
# No Javascript

# Hiding sensitive data
Ref to OWASP
- Passwords
- PKs

# File upload

# Captcha

# PGP

# Bitcoin

# Admin interface