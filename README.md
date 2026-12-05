# Silverstripe E-commerce hosted Verifone Payment Gateway

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-payment-verifone.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-payment-verifone)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-payment-verifone/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-payment-verifone/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-payment-verifone/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-payment-verifone?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/payment-verifone/version)](https://packagist.org/packages/sunnysideup/payment-verifone)
[![License](https://poser.pugx.org/sunnysideup/payment-verifone/license)](https://packagist.org/packages/sunnysideup/payment-verifone)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/payment-verifone/d/monthly)](https://packagist.org/packages/sunnysideup/payment-verifone)

## TL;DR

### Outstanding issues (Silverstripe 6 review)

- src/Connect.php: API endpoint and API key are placeholders (`YOUR_...`) and the class is an unfinished stub that uses die()/header()/exit instead of config and Silverstripe HTTP responses; no open redirect validation of the returned URL - minor.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/payment-verifone
```

### Configuration

In the `_config` folder you will find the `payment-verifone.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `payment-verifone.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
