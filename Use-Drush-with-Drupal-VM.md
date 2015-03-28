If you have Drush installed on your host workstation, and would like to interact with a Drupal site running inside Drupal VM, you can add a Drush alias to do so.

Normally, you can add drush alias files in `~/.drush` for all the sites you work on, so it's easier to manage all your sites with Drush. Create the file `~/.drush/drupalvm.aliases.drushrc.php`, with the following contents:

```php
<?php

/**
 * Drupal VM drush aliases.
 *
 * @see example.aliases.drushrc.php.
 */

$aliases['drupaltest.dev'] = array(
  'uri' => 'drupaltest.dev',
  'root' => '/var/www/drupal',
  'remote-host' => 'drupaltest.dev',
  'remote-user' => 'vagrant',
  'ssh-options' => '-o PasswordAuthentication=no -i ~/.vagrant.d/insecure_private_key',
);
```

Now, you should be able to use drush to manage your Drupal VM site (in this case, the default `drupaltest.dev` site; adjust the alias configuration according to your own site configuration), with commands like:

    $ drush @drupaltest.dev status
