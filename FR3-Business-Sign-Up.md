### Overview
This section describes the business sign up process.

The sign-up flow is presented on the scheme:
[Google Drive](https://docs.google.com/drawings/d/1mbZQ8xLcYQa-gDa6dh5-Z-TvTWtR9PdCP7AqTuc2hUw/edit?usp=sharing)

### BSU-1 Business Sign Up Application
**BSU-1.1** In order to sign-up, the business should fill up a sign-up application. In the sign-up application, a business should provide the following fields:
1. First name (required, 50 chars max)
2. Last name (required, 50 chars max)
3. Email address (required)
4. Phone number (required)
5. Organization name (required)
6. Organization address (required)
7. Website (optional)
8. Comment to the application (optional)
9. Country (required)

**BSU-1.2** The sign-up application can have the following states:
1. Undefined
2. Active
3. Withdrawn
4. Approved
5. Rejected

**BSU-1.2** The application should be saved to the database with **Undefined** status at first.

_**BSU-1.3** Administrator should be notified via email about the received application._

_**BSU-1.4** The business should be notified via email that we received its application._

_**BSU-1.5** The business should be able to withdraw an application via a special link._

### BSU-2 Approval Process
**BSU-2.1** Active status is assigned to the application in case the approval process has started.

_**BSU-2.2** The business should be notified via email that the approval process has started._

**BSU-2.3** In case the application is rejected. The status of the sign-up application should be set to **Rejected**. This will mean that we haven't approved the application and won't let the business to sign in. _An appropriate email should be sent to the business email._

**BSU-2.4** In case the application is approved. The status of the sign-up application should be set to **Approved**. This will mean that we approved the application. The next steps will be described in [BSU-3](https://github.com/antonbubel/beer-today/wiki/FR3-Business-Sign-Up#bsu-3-signing-up).

### BSU-3 Signing Up
**BSU-3.1** When the **Approved** status is assigned to the application. _The email with a sign-up link should be sent to the business email._

**BSU-3.2** The sign-up link should be bound with the approved application.

**BSU-3.3** The sign-up link can be used only once.

**BSU-3.4** The token in the sign-up link should be cryptographically secure to avoid any security issues.

**BSU-3.5** To sign-up business should provide the following fields:
1. Password (required)

**BSU-3.6** Other fields should be automatically transferred from the sign-up application.

### TODO:
Please visit [TODO](https://github.com/antonbubel/beer-today/wiki/FR2-User-Sign-Up#todo) section of the [FR2 User Sign Up](https://github.com/antonbubel/beer-today/wiki/FR2-User-Sign-Up).