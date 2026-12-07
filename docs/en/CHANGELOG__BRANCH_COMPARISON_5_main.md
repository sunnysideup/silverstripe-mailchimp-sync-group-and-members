# Breaking changes: 5 -> main

Compared: `5` (3a520ed) -> `main` (c7a4029), generated 2026-12-07.

## Summary

`main` requires Silverstripe framework 6 and admin 3, and moves `MailchimpSyncInterface` into a namespace.

## Breaking changes

### PHP

- `MailchimpSyncInterface` (`src/Interfaces/MailchimpSyncInterface.php`) was in the global namespace. It is now `Sunnysideup\MailchimpSyncGroupAndMembers\Interfaces\MailchimpSyncInterface`. Custom classes that implement it, type-hint it, or reference `\MailchimpSyncInterface` will break. Fix: update the `use` statements and references to the new namespace.
- `MailchimpLog::getCMSFields()` now HTML-escapes the `Response` output. The CMS display of the log response changes. This is unlikely to break anything.

### Composer

- `silverstripe/framework` changed from `^5.0` to `^6.3.10`. Sites on Silverstripe 5 cannot install this branch. Fix: upgrade the site to Silverstripe 6 first.
- `silverstripe/admin` changed from `^2.0` to `^3.0`, which is the matching major version for framework 6.
- The `require-dev` packages were removed: `phpunit/phpunit`, `squizlabs/php_codesniffer`, `silverstripe/standards`, `phpstan/extension-installer`, `silverleague/ideannotator` and `sunnysideup/sswebpack_engine_only`. Anyone relying on this module to pull in these dev tools must require them directly.
