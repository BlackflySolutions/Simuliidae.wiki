The evaluation function of this project requires docker and docker-compose to be installed and available, and bash available on the command line.

The primary goal is to demonstrate the capabilities of CiviCRM to a potential adopter.

It can also be used to demonstrate Drupal without CiviCRM, and to demonstrate how this project (Simuliidae) works.

For each major version of Drupal, there are plain Drupal and CiviCRM versions. Only those that have been tested will be documented below.

## Drupal 7

The Drupal 7 version is based on the [Docker Official Image of drupal](https://hub.docker.com/_/drupal/).

### Drupal 7, no CiviCRM

1. Clone the repository, master branch.

2. cd to the project directory and run "bash stack-generate.sh 7/apache compose"

3. run "bash compose.sh evaluate build"

4. run "bash compose.sh evaluate up"

This will generate a working but empty Drupal site, using the configuration in the vsite/evaluate.env file.