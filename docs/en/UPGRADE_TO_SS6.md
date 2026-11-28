# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Dependency constraints changed in `composer.json`:

| Package | Old | New |
|---|---|---|
| `silverstripe/framework` | `^5.0` | `^6.0` |
| `silverstripe/admin` | `^2.0` | `^3.0` |

- Update your project to Silverstripe CMS 6 before installing this version. It is not compatible with CMS 5.
- `drewm/mailchimp-api` stays at `^2`.

**🚨 CRITICAL REVIEW REQUIRED: `drewm/mailchimp-api` was not bumped or tested in this diff. Confirm `^2` works on the PHP version required by CMS 6 and that the sync still runs against the live Mailchimp API.**

### Dev dependencies

- Remove `phpunit/phpunit` from the module's `require-dev`. It is no longer declared, so rely on the version supplied by `silverstripe/framework` v6 for tests.
- Replace `sunnysideup/sswebpack_engine_only` `5.x-dev` with `dev-main`.

**🚨 CRITICAL REVIEW REQUIRED: `sswebpack_engine_only` now tracks an unstable branch (`dev-main`) and `silverleague/ideannotator` is still `*`. Pin both to tagged, CMS 6 compatible releases before release.**

## API changes

⚠️ **BREAKING CHANGE:** `MailchimpSyncInterface` is now namespaced.

It was previously declared in the global namespace (so it could not be autoloaded under PSR-4). It is now:

```php
Sunnysideup\MailchimpSyncGroupAndMembers\Interfaces\MailchimpSyncInterface
```

- Replace `use MailchimpSyncInterface;` with `use Sunnysideup\MailchimpSyncGroupAndMembers\Interfaces\MailchimpSyncInterface;` in any class that implements or type-hints it.
- Replace any global `\MailchimpSyncInterface` references (including in YAML config, e.g. `Injector` or `implements` strings) with the fully qualified name above.

## Security

- `MailchimpLog::getCMSFields()` now HTML-escapes the stored Mailchimp response before rendering it in the CMS (XSS fix). No action needed. If you subclass `MailchimpLog` or copy this field, apply `htmlspecialchars()` to the output too.

## Housekeeping

- `composer.json` was reformatted from 2-space to 4-space indentation (no functional change).
- `.agents/` is now git-ignored.
- `docs/en/FINAL_REVIEW.md` was added with notes from the upgrade review.
