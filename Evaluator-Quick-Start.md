The evaluation function of this project requires docker and docker-compose to be installed and available, and bash available on the command line.

The primary goal is to demonstrate the capabilities of CiviCRM to a potential adopter.

It can also be used to demonstrate Drupal without CiviCRM, and to demonstrate how this project (Simuliidae) works.

For each major version of Drupal, there is a Drupal-only version in the "master" branch, and a separate one including CiviCRM, in the "civicrm-5" branch. Only those that have been tested will be documented below.

## Drupal 7

The Drupal 7 version is based on the [Docker Official Image of drupal](https://hub.docker.com/_/drupal/).

### Drupal 7, no CiviCRM

1. Clone the repository, master branch.

2. cd to the project directory and run "bash stack-generate.sh 7/apache compose"

3. run "bash compose.sh evaluate build"

4. run "bash compose.sh evaluate up"

This will generate a working but empty Drupal site, using the configuration in the vsite/evaluate.env file.

### Drupal 7 with CiviCRM

1. Clone the repository, civicrm-5 branch.

2. cd to the project directory and run "bash stack-generate.sh 7/apache compose"

3. run "bash compose.sh evaluate build"

4. run "bash compose.sh evaluate up -d"

5. run "docker logs -f evaluate_admin_1"

This will generate a working but empty Drupal site, using the configuration in the vsite/evaluate.env file. When it's finished, you'll see something like this:

<pre>Site Installation Completed
Login using the following url
http://localhost:1978/user/reset/1/1583247942/Ael4RWt8HOTQtGL8R5VuVOr6KgoddEhExEunYhLDF7Y/login
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 192.168.128.4. Set the 'ServerName' directive globally to suppress this message
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 192.168.128.4. Set the 'ServerName' directive globally to suppress this message
[Tue Mar 03 15:05:43.206812 2020] [mpm_prefork:notice] [pid 248] AH00163: Apache/2.4.25 (Debian) PHP/7.3.15 configured -- resuming normal operations
[Tue Mar 03 15:05:43.206847 2020] [core:notice] [pid 248] AH00094: Command line: 'apache2 -D FOREGROUND'</pre>

Note the line "Login using the following url" - that will allow you to auto-login to the site. From there, you'll probably want to go to:
<pre>http://localhost:1978/civicrm/admin</pre>
To explore your CiviCRM installation.