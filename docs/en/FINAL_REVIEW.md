## Fixed
- src/Interfaces/MailchimpSyncInterface.php: interface was in the global namespace in a PSR-4 file, so it could not autoload; added the `Sunnysideup\MailchimpSyncGroupAndMembers\Interfaces` namespace.
- src/Api/MailchimpSync.php: updated `use` statement to the namespaced interface.
- src/Model/MailchimpLog.php: escaped the Mailchimp response in the CMS `LiteralField` (XSS).
