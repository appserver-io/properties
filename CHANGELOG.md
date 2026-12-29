# Version 4.0.0

## Bugfixes

* None

## Features

* Compatibility with PHP 8 (requires at least 8.2)
* Property filter matches the signature of \php_user_filter
* Declare nullable parameters explicitly
* Switch unit tests to PHPUnit 10.5

# Version 3.0.0

## Bugfixes

* None

## Features

* Refactoring to work with PHP 7
* Switch to latest appserver-io/collections branch ~2.0

# Version 2.1.0

## Bugfixes

* None

## Features

* Switch to latest appserver-io/lang branch ~3.0

# Version 2.0.0

## Bugfixes

* None

## Features

* Add third parameter scannerMode to Properties::load() method
* Add PropertiesUtil::replaceProperties() method to replace the properties it the passed properties instance

# Version 1.1.0

## Bugfixes

* None

## Features

* Add new utility class providing some helper functionality to handle properties files

# Version 1.0.0

## Bugfixes

* None

## Features

* Switched to stable dependencies due to version 1.0.0 release

# Version 0.2.0

## Bugfixes

* Added missing dependency to appserver-io/lang package

## Features

* Applied new file name and comment conventions

# Version 0.1.2

## Bugfixes

* Fix writing error in use statement for NullPointerException in Properties class

## Features

* Add new PropertiesInterface

# Version 0.1.1

## Bugfixes

* None

## Features

* Refactoring ANT PHPUnit execution process
* Composer integration by optimizing folder structure (move bootstrap.php + phpunit.xml.dist => phpunit.xml)
* Switch to new appserver-io/build build- and deployment environment