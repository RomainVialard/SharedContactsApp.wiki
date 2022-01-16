After clicking the **Create credentials** button on the Contacts API page, you are taken to the APIs and services page and are asked a number of questions.

1. **Credential type**.<br>
Select _Contacts API_.<br>
Select _User data_.<br>
Click **Next**.

2. **OAuth consent screen** - Provide App information<br>
_App name_: Enter the name of your script, app or whatever you are creating. This is visible to the user when authorising your app for the first time.<br>
_User support email_: Select an email address where users can contact you for support.<br>
_Developer contact information_: Google may reach out to this address. You can type in any address you wish to use here.<br>
**Save and continue**

3. **Scopes**<br>
It's actually not absolutely necessary to add scopes here, unless you are creating an addon, then you must, as that will be part of your addon verification process. If you're only ever going to use your script as a standalone or embedded script, it's not absolutely necessary. You can also add the scopes at a later date, if you need.<br>
**Save and continue**

4. **OAuth Client ID**<br>
_Application type_: Select _Web application_.<br>
_Name_: Again write the name of your app. (This Oauth client  name is only visible to you, so if you need, you can name it differently.)<br>
_Authorised JavaScript origins_: Click _Add uri_ and paste `https://script.google.com`<br>
_Authorised redirect URIs_: Click _Add uri_ and paste the code below<br>
`https://script.google.com/macros/d/{PROJECT KEY}/usercallback`
<br>Replace {PROJECT KEY} with the project ID of your script, which you can find on the _Project settings_ page in the script editor.<br>
Then click **CREATE**.

5. **Your credentials**<br>
You are offered to download your credentials, but you don't have to.<br>
**DONE**

![image](https://user-images.githubusercontent.com/12572734/149661383-8433d137-8a65-4f4e-86b1-fbd6c9a4545d.png)