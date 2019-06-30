Third Party App: The application trying to access the users information.

API: Resource server

User: Resource owner

Redirect URI: An authorized redirection to prevent some attacks

Client ID: Public information used to build urls for the client

Client Secret: Confidential information that no one should access

Oauth: A standard for which users can grant applications or other websites access to their information without giving their passwords

Token: an exchange piece that gets used in 3rd party applications in exchange for user credentials

OAuth 1.0: requires 2 security token and had users do more steps to authenticate include routing and rerouting to various steps. I.E user -requests a token -> user gets rerouted to oath provider -> user grants access -rerouting back to the application -> user exchanges token for access -> grant access token -> user connects successfully

Oath 2.0: contains only one security token and requires less steps then Oath 1.0. I.E user requests access -> redirect to oath provider - user agrees->  user goes back to the app -exchange token for access-> user is in the app.

Google OAuth: Enables users to be able to log into the third party app using their Google information

OAuth was created in 2007