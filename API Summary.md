|Route|Description|Link|
|-----|-----------|----|
|GET /api/accounts|Returns all accounts saved on the system.|[link](https://github.com/make-sans/4-sem-project/wiki/API-Documentation#get-apiaccounts)|
|POST /api/register|Tries to register an account on the system.| [link](https://github.com/make-sans/4-sem-project/wiki/API-Documentation#post-apiregister)|
|GET /api/confirm/{token}|Verifies an account that's bound to a `token`|[link](https://github.com/make-sans/4-sem-project/wiki/API-Documentation#get-apiconfirmtoken)|
|POST /api/auth|Authenticates the account and sends back a JWT token for further use. Tokens expire in 1 hour.|[link](https://github.com/make-sans/4-sem-project/wiki/API-Documentation#post-apiauth)|
|GET /api/auth/user|Checks the token sent with the request and returns the account info **EXCEPT** the password or the password hash.|[link](https://github.com/make-sans/4-sem-project/wiki/API-Documentation#get-apiauthuser)|
|POST /api/project|Creates a new project and the user making the request is going to be the owner of the project.|[link](https://github.com/make-sans/4-sem-project/wiki/API-Documentation#post-apiproject)|