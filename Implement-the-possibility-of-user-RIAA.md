Create a mechanism for registration, identification, authentication and authorization (RIAA) the user, which provides the opportunity to carry out RIAA using e-mail.

Mechanism RIAA provides the following functions:
- management of the RIAA system using e-mail.
- management user.

User registration attributes:
<body>
              <table border = "3"  width = "50%" cellpadding = "5">
<tr>
                  <th > № </th>
                  <th > Name attribute</th>
                  <th > Obligation </th>
                  <th > Description the attribute</th>
</tr>
<tr>
                  <td> 1 </td>
                  <td> ID</td>
                  <td> yes</td>
                  <td>The ID the user record</td> </td>
<tr>
                  <td> 2 </td>
                  <td> Login</td>
                  <td> yes </td>
                  <td>Login to the system (e-mail).</td>
</tr>
<tr>
                  <td> 3 </td>
                  <td> Password hash</td>
                  <td> yes</td>
                  <td>Encrypted user password</td>
</tr>
              </table>
</body>

### User registration:
The user can register using his e-mail account. User registration using the "e-mail" method involves:
1. initiation of registration using the "e-mail" method;
1. search for an account by the entered e-mail, which acts as a login;
1. saving account data (e-mail).

**Initiation of registration using the "e-mail" method.**
An unregistered user goes to the registration page and initiates it using e-mail, enters e-mail, password, gives consent to data processing and initiates registration.

The system checks the compliance of the entered e-mail and password with the requirements.

**Requirements for e-mail:**
* mailbox@hostname;
* a-z, 0-9, ".", "-", "_";
* mandatory presence of the "@" symbol, which separates the user name of the postal system from the domain name;
* mandatory presence of at least one character "." in the domain name;
* there must be at least 2 characters between the dot and the "@" symbol;
* there must be at least four characters to the left of "@".

**Password requirements:**
* number of characters [8-14];
* available characters [0-9,A-Z, a-z];
* the alphanumeric part of the password must contain both lowercase and uppercase letters.

The password requirements must be displayed to the user below the password input field in case the password value is not entered in accordance with the requirements.
If the entered e-mail and password do not meet the requirements, the System does not allow the user to initiate registration.

**Search for an account by the entered e-mail, which acts as a login.**

The system checks the accounts in the database on the server for the presence and complete coincidence of login e-mails with already registered accounts.

If a complete match between login and e-mail is not found, the System proceeds to e-mail confirmation by sending a message with a link.

If an account is found, the System does not register the user and reports: "An account with this e-mail already exists. Log in."

**Saving account data (e-mail).**

An unregistered user initiated and successfully completed registration in the System using e-mail. After successful registration, the System registers the user's account and notifies him of the successful creation of the account.
Message text:

"Account successfully created."

After that, the data will be saved and the user will be redirected to the System page where the registration was made.

### User identification:

User identification in the system is ensured by sending a request with the parameters:
client_id;
client_secret;
email

### User authentication and authorization:

After entering the login email, the System must authenticate the User of the information resource. After successful authentication, the User must be authorized.

### Process description:

The system receives the request, identifies the client by email and proceeds to client authentication. If the System did not identify the client, the process ends.
In order to authenticate the client, the system checks the client's client_secret. If the check is positive, the System confirms the client's authentication and proceeds to the client's authorization. If the result is negative, the system does not confirm the client's authentication.