# Class Contact
| Member  | Type | Description |
| ------------- | ------------- | ------------- |
| getId  | String  | Gets the id (unique identifier) of the Shared Contact.  |
| getFullName  | String | Gets the full name (first name and last name) of the  Shared Contact. |
| getGivenName | String | Gets the given name (first name) of the  Shared Contact. |
| getFamilyName | String | Gets the family name (last name) of the  Shared Contact. |
| getCompanyName | String | Gets the company name. |
| setCompanyName | | Sets the company name. |
| getDepartment | | Gets the department name. |
| setDepartment | | Sets the department name. |
| getJobTitle | String | Gets the job title. |
| setJobTitle | | Sets the job title. |
| getEmails  | [EmailField[]](https://developers.google.com/apps-script/class_emailfield.html) | Get the email addresses of this Shared Contact. |
| getOfficeLocation | | Gets the office location (non clickable address details). |
| setOfficeLocation| | 	Sets the office location (non clickable address details). |
| addEmail | [EmailField](https://developers.google.com/apps-script/class_emailfield.html) | Add an email address with a standard label (ContactsApp.Field.HOME_EMAIL, ContactsApp.Field.WORK_EMAIL). Custom label strings are not supported. |
| getAddresses |  [AddressField[]](https://developers.google.com/apps-script/class_addressfield.html) | Get all addresses for this  Shared Contact , optionally matching a particular ContactsApp.Field. |
| addAddress | [AddressField](https://developers.google.com/apps-script/class_addressfield.html)| Add an address with a standard label (ContactsApp.Field.WORK_ADDRESS, ContactsApp.Field.HOME_ADDRESS). Custom label strings are not supported. |
| getPhones | [PhoneField[]](https://developers.google.com/apps-script/class_phonefield.html) | Gets all phone numbers for this  Shared Contact , optionally matching a particular ContactsApp.Field. |
| addPhone | [PhoneField](https://developers.google.com/apps-script/class_phonefield.html) | Add a phone number with a standard label (ContactsApp.Field.WORK_PHONE, ContactsApp.Field.WORK_FAX, ContactsApp.Field.MOBILE_PHONE, ContactsApp.Field.HOME_PHONE, ContactsApp.Field.HOME_FAX). |
| getCustomFields | [CustomField[]](https://developers.google.com/apps-script/class_customfield.html) | Gets all custom fields for this  Shared Contact , optionally matching a custom label string. |
| addCustomField | [CustomField[]](https://developers.google.com/apps-script/class_customfield.html) | Add a custom field with a custom label string. |
| getUrls | [UrlField[]](https://developers.google.com/apps-script/reference/contacts/url-field) | Gets all the URLs for this  Shared Contact , optionally matching a particular field. |
| addUrl | [UrlField](https://developers.google.com/apps-script/reference/contacts/url-field) | Adds a URL with a standard label.(ContactsApp.Field.WORK_WEBSITE and others). Custom label strings are not supported. |
| hasProfilePicture | Boolean | Returns true if the Shared Contact has a picture. |
| getProfilePicture | [Blob](https://developers.google.com/apps-script/class_blob.html) | Get the profile picture of the Shared Contact. |
| setProfilePicture | | Set the profile picture of the Shared Contact. |