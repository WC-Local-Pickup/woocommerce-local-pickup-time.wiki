This page will guide you through the process of setting up the plugin development environment on your local machine. It should work on Linux, macOS, or Windows 10 with the Linux Subsystem.

## Pre-requisites
Before starting, make sure you have the following software installed and working on your machine:

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to clone the WooCommerce repository (or your fork of the WooCommerce repository).
2. [NPM](https://www.npmjs.com/get-npm) to install Node packages used to build assets and other tasks.
3. [Composer](https://getcomposer.org/download/) to install PHP packages required by the plugin & WooCommerce. It's also necessary to use the PHP CodeSniffer that ensures your code follows code standards.
4. [Docker](https://docs.docker.com/get-docker/) & Docker Compose(separate [download on Linux](https://docs.docker.com/compose/install/))

## Clone the repository
In your terminal, replacing USER_NAME with your GitHub username::
```
$ git clone git@github.com:USER_NAME/woocommerce-local-pickup-time.git
```

## Install dependencies
1. Change to plugin clone directory:
```
$ cd ~/<your clone path>/woocommerce-local-pickup-time
```
2. Install Composer dependencies:
```
$ composer install
```
3. Install NPM dependencies:
```
$ npm install
```
4. Setup run-time version of WooCommerce:
```
$ cd ~/<your clone path>/woocommerce-local-pickup-time/vendor/woocommerce/woocommerce
$ npm install
$ composer install
$ npm run build
```

## Setup Local Docker Environment
1. Install WordPress Core instance:
```
$ npm run env install
```
2. Startup Local Development instance:
```
$ npm run env start
```
3. Shutdown Local Development instance:
```
$ npm run env stop
```

### Local Development Environment Advanced Topics
This plugin uses the NPM WordPress [scripts package](https://www.npmjs.com/package/@wordpress/scripts) for local development and builds.