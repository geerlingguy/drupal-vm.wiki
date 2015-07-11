Behat is an open source behavior-driven development tool for PHP. You can use Behat to build and run automated tests for site functionality on your Drupal sites, and Drupal VM has excellent built-in support for Behat, using Selenium to run tests in a headless instance of FireFox.

## Getting Started

To make Behat available globally for all your projects within Drupal VM, make the following changes inside `config.yml`, then run `vagrant up` (or `vagrant provision` if the VM is already built):

```yaml
# Make sure selenium is not commented out in the list of installed_extras:
installed_extras:
  [...]
  - selenium
  [...]

# Make sure the following four packages are in composer_global_packages:
composer_global_packages:
  - { name: behat/mink, release: '1.5.*@stable' }
  - { name: behat/mink-goutte-driver, release: '*' }
  - { name: behat/mink-selenium2-driver, release: '*' }
  - { name: drupal/drupal-extension, release: '*' }
```

After Drupal VM is finished provisioning, you should be able to log in and run the following command to make sure Behat is installed correctly:

```
$ behat --version
behat version 3.0.15
```

_You can also include the `behat/*` and `drupal/drupal-extension` directly in your project's `composer.json` file, and install the dependencies per-project. Either option (installing globally, like above, or installing per-project) is perfectly acceptable._

TODO.