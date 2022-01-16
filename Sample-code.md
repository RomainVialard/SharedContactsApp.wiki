If you only have a few Domain Shared Contacts then this simple code can be used to verify that the library has been set up correctly.

    function listContacts() {
      var contacts = SharedContactsApp.getContacts();
      for (i in contacts) {
        Logger.log(contacts[i].getFullName());
      }
    }

But, if you have many contacts, you need paging, or the code will timeout.<br>
Here's a simple sample code with paging, which also grabs a few more attributes.

    function listAllContacts() {
      var contacts = null;
      var token = null;
      do {
        var result = SharedContactsApp.getContactsForPaging(token);
        contacts = result.getContacts();
        token = result.getToken();
        for (var i = 0; i < contacts.length; i++) {
          Logger.log(contacts[i].getId());
          Logger.log(contacts[i].getGivenName());
          Logger.log(contacts[i].getFamilyName());
          var emails = contacts[i].getEmails();
          for (var j in emails) {
            Logger.log(emails[j].getAddress());
            email = emails[j].getAddress();
          }
          // Turn the variables into an array so it can be reused
          var contact = [id, firstname, lastname, email];
          Logger.log(contact);
        }
      } while (token != null);
    }

When you select the function to run and click the **Run** button, you will be asked to authorise your script to run with your account.

Depending on how many contacts you have, that test run may take a long time.

Here's an example of how to change the title of a contact.

    function changeJobTitle() {
      var contact = SharedContactsApp.getContactById('29b752309308b10');
      profile.setJobTitle('Google Apps Expert');
    }