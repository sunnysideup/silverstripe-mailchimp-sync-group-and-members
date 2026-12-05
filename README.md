# Silverstripe Module to Synchronise Groups and Members with Mailchimp

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-mailchimp-sync-group-and-members.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-mailchimp-sync-group-and-members)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-mailchimp-sync-group-and-members/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-mailchimp-sync-group-and-members/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-mailchimp-sync-group-and-members/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-mailchimp-sync-group-and-members?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/mailchimp-sync-group-and-members/version)](https://packagist.org/packages/sunnysideup/mailchimp-sync-group-and-members)
[![License](https://poser.pugx.org/sunnysideup/mailchimp-sync-group-and-members/license)](https://packagist.org/packages/sunnysideup/mailchimp-sync-group-and-members)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/mailchimp-sync-group-and-members/d/monthly)](https://packagist.org/packages/sunnysideup/mailchimp-sync-group-and-members)

## TL;DR

Please set the following in your `.env` file:

`SS_MAILCHIMP_API_KEY` (string, required)
`SS_MAILCHIMP_LIST_ID` (string, required)
`SS_HAS_MAILCHIMP_SUBSCRIBE_PERMISSION` (bool, optional, set to true to skip double-opt-in)

You can get these from your MailChimp account.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/mailchimp-sync-group-and-members
```

### Configuration

In the `_config` folder you will find the `mailchimp-sync-group-and-members.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `mailchimp-sync-group-and-members.yml.example` files into your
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
