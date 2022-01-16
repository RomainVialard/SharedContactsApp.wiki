Version 34, January 2022<br>
Now uses Apps Script built-in oauth. No need for the external oauth library anymore. Still requires the old runtime (not compatible with V8).

Version 33, March 2015<br>
OAuth 2.0 (only) support due to deprecation of OAuth 1 on 20 April 2015. For How To see OAuth 2 with SharedContactsApp.

Version 30, November 2013<br>
CreateContact now supports single quotes in the email address. e.g. Sinead O'Connor <sinead.o'connor@example.com>. Ref this SO answer.

Version 29, November 2013<br>
Ampersands are now supported in the firstname and lastname when creating a contact.

Version 28, November 2013<br>
The fields UrlField and AddressField are now deleted if their value is being set to an empty string.

Version 27, November 2013<br>
Issue 66: CustomField.setValue() now correctly allows you to set a value after previously setting to blank.

Version 26, Aug 2013<br>
Reauthorised ProfilesApp to use Session.getEffectiveUser() as per Google documentation alert here https://developers.google.com/apps-script/scripts_google_accounts#reauth today. If you have a script that you've upgraded to use the new authorization experience and your script includes SharedContactsApp, then you need to follow those same instructions.

Version 25, June 2013<br>
First release