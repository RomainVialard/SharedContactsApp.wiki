| Member  | Type | Description |
| ------------- | ------------- | ------------- |
| getContacts  | Contact[]  | Returns the first 25 shared contacts on the domain  |
| getContactById  | Contact  | Returns the contact with the given Id  |
| getContactsForPaging  | Result  | Returns the first contacts on the domain continuing where the token from the previous lookup left off + the next token  |
| createContact  | Contact  | Creates a new shared contact  |
| deleteContact  | void  | Deletes the shared contact  |