### Simple
If you only have a few Domain Shared Contacts then this simple code can be used to verify that the library has been set up correctly. When you select the function to run and click the **Run** button, you will be asked to authorise your script to run with your account.<br>
Depending on how many contacts you have, the test run may take a long time.

    function listContacts() {
      var contacts = SharedContactsApp.getContacts();
      for (i in contacts) {
        Logger.log(contacts[i].getFullName());
      }
    }

### Here's an example of how to change the title of a contact.

    function changeJobTitle() {
      var contact = SharedContactsApp.getContactById('29b752309308b10');
      profile.setJobTitle('Google Apps Expert');
    }

### If you have many contacts, you need paging, or the code will timeout.<br>
Here's a simple sample code with paging, which also grabs a few more attribute, and puts it all into an array.

    function listAllContacts() {
      var contacts = null;
      var token = null;
      var contactsArray = [["Id", "GivenName", "FamilyName", "Email"]]; // Set up the array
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
          contactsArray.push([id, firstname, lastname, email]); // Push each contact into the larger array
        }
      } while (token != null);
      Logger.log(contactsArray); // Not sure if this is an array, or array of arrays? I think the latter
    }

### Export data to Google Sheet
Here I took a sample from another tool, which exports Chrome devices to a Google Sheet.
Had to replace some of the logic, since there is paging built into this library.
Took a long time before I figured out where my mistakes were, but now it works! :-)

    function exportContacts() {
      var contacts = null;
      var token = null;
      // Set the active sheet be the one called "Contacts".
      var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Contacts');
      // Create an array with the following columns
      var contactsArray = [["Id", "GivenName", "FamilyName", "Email"]];
      do {
        var result = SharedContactsApp.getContactsForPaging(token);
    
        var contacts = result.getContacts(); // I thought this was an array with data I could re-use like my old code, but it perhaps lists only contact Ids?
    
        token = result.getToken();
        if (contacts && contacts.length > 0) {
          for ( var i = 0; i < contacts.length; i++) {
    
            // For each contact pull the data for Id, GivenName, FamilyName, Emails, and set the appropriate variables
            // If the field doesn't have any data, set "", so the variable is empty, and doesn't print "undefined" in the cell
            // In the end push all the contacts to an array, which is then sent to the spreadsheet
    
            var contact = contacts[i];
            if (contact.getId()) { var id = contact.getId() } else { var id = "" }
            Logger.log(id);
            
            if (contact.getGivenName()) { var firstname = contact.getGivenName() } else { var firstname = "" }
            Logger.log(firstname);
            
            if (contact.getFamilyName()) { var lastname = contact.getFamilyName() } else { var lastname = "" }
            Logger.log(lastname);
    
            // Emails are in a subvariable, and needs to be resolved in a separate loop
            var emails = contacts[i].getEmails();
              for (var j in emails) {
                // Logger.log(emails[j].getAddress());
                email = emails[j].getAddress();
                Logger.log(email);
              }
    
            // Push variables into an array
            contactsArray.push([id, firstname, lastname, email])
          }
        }
      }
      // while (pageToken);
      while (token != null);
        // Sort columns A2:D according to the content in column B (2).
        // Yes, it's a bit weird that column A sometimes is 0 and other times 1
        // Column 2 is GivenName - you can sort by another column, if you want
        // Also set the range the script should update to 4 (D) so it doesn't touch content in columns E+ 
      sheet.getRange(1, 1, contactsArray.length, 4).setValues(contactsArray);
      var range = sheet.getRange("A2:D");
      range.sort(2);
    }