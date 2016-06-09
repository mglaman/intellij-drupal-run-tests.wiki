# Drupal Run Tests Plugin

With Drupal Test Runner, a new run configuration is added to PhpStorm specifically for Drupal's test running script run-tests.sh. This allows you to run Simpletest, Unit, Kernel, Functional, and FunctionalJavascript tests with one single runner.

## Configure the environment settings

![Configure Simpletest URL and database string](https://raw.githubusercontent.com/mglaman/intellij-drupal-run-tests/master/docs/Configure_Environment.png)

* **Simpletest URL** The base URL of the root directory of this Drupal checkout. Use a https:// URL to force all tests to be run under SSL.
* **Simpletest DB** A URI denoting the database driver, credentials, server hostname, and database name to use in tests. Required when running tests without a Drupal installation.

![Use SQLite](https://raw.githubusercontent.com/mglaman/intellij-drupal-run-tests/master/docs/Configured_Environment_SQLite.png)

* **SQLite** Run tests using an SQLite database instead of MySQL or other
* **SQLite path**  A pathname to use for the SQLite database of the test runner.