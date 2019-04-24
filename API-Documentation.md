# Accounts, registration and authentication

## GET /api/accounts
Returns all accounts saved on the system. 
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`ADMIN TOKEN`|An authorization JWT token for an account that's considered an admin account.|
#### Request body
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Returns all accounts saved in the database.|
|401|Not authenticated.|

## POST /api/register
Tries to register an account on the system.
#### Request headers
None required.
#### Request body
Type: `application/json`

Fields:

|Name|Type|Description|
|----|----|-----------|
|username|string|The username of the new account.|
|email|string|The email of the new account.|
|password|string|The plaintext password for the new account.|
|password2|string|The plaintext password repeated for confirmation.|

Example:
```json
{
  "username": "MyAwesomeUsername",
  "email": "mail@mail.com",
  "password": "VeryStrongPassword",
  "password2": "VeryStringPassword"
}
```
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Account creation was successful and all the data was saved. Including, a verification emial was sent to the provided email address.|
|400|One or more of the required fields is missing or incorrectly formatted.|
|409|The provided email is already in use by another account.|

## GET /api/confirm/{token}
Verifies an account that's bound to a `token`
#### Request headers
None required.
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Account has been verified successfuly. User can now login.|
|400|Either the `token` provided doesn't exist or the account bound to `token` has already been verified.

## POST /api/auth
Authenticates the account and sends back a JWT token for further use. Tokens expire in 1 hour.
#### Request headers
None required.
#### Request body
Type: `application/json`

Fields:

|Name|Type|Description|
|----|----|-----------|
|email|string|The email of an existing account.|
|password|string|The plaintext password of the account.|

Example:
```json
{
  "email": "mail@mail.com",
  "password": "VeryStrongPassword"
}
```
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Authentication successful. JWT is sent in the response body.|
|400|One or more of the required fields is missing or incorrectly formatted.|
|401|Email or password is incorrect.|

## GET /api/auth/user
Checks the token sent with the request and returns the account info **EXCEPT** the password or the password hash.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`Account token`|An authorization JWT token for an account that's registered on the system.|
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Returns a JSON object with account information **EXCEPT** the password or password hash.
|401|Not authenticated|

## GET /api/accounts/projects
Gets all projects created by the authorized user.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`Account token`|An authorization JWT token for an account that's registered on the system.|
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|User owned projects sent with response body. If no projects are found, an empty array is returned.|
|401|Not authenticated.|

# Projects

## POST /api/project
Creates a new project and the user making the request is going to be the owner of the project.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
Type: `application/json`

Fields:

|Name|Type|Description|
|----|----|-----------|
|title|string|The title of the project. Must be unique.|
|[publicDescription]|string|The description that everyone is going to see for the project.|
|[privateDescription]|string|A description only for those who work on the project.|
|[interests]|array|An array of the interests this project is covering.|
|[skills]|array|An array of the skills this project requires/is going to teach|
|private|boolean|If this project is going to be private or not.|

Example:
```json
{
  "title": "My new awesome project",
  "publicDescription": "A small project just for fun.",
  "privateDescription": "Actually it's an awesome project, but don't let the others know",
  "interests": ["gaming", "design", "graphics"],
  "skills": ["c++", "unity", "unreal engine"],
  "private": true
}
```
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|The project was created successfuly|
|400|One or more of the fields are incorrectly formatted.|
|409|A project with the same title already exists under this account's ownership.|

## GET /api/project/{id}
Get's a project with `id` that's saved on the system.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Project found and returned in response body.|
|404|Project couldn't be found in the system.|

## PUT /api/project/{id}
Updates a project given it's `id`. Only the owner of the project is able to make such requests.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
Send only the fields that are to be changed on the project.

Type: `application/json`

Fields:

|Name|Type|Description|
|----|----|-----------|
|[title]|string|The title of the project. Must be unique.|
|[publicDescription]|string|The description that everyone is going to see for the project.|
|[privateDescription]|string|A description only for those who work on the project.|
|[interests]|array|An array of the interests this project is covering.|
|[skills]|array|An array of the skills this project requires/is going to teach|
|[private]|boolean|If this project is going to be private or not.|

Example:
```json
{
  "title": "My new awesome project",
  "publicDescription": "A small project just for fun.",
  "privateDescription": "Actually it's an awesome project, but don't let the others know",
  "interests": ["gaming", "design", "graphics"],
  "skills": ["c++", "unity", "unreal engine"],
  "private": true
}
```
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Project updated and new project information sent with response body.|
|400|One or more of the fields is not sent under the correct formatting.|
|401|Not authenticated.|
|404|Project couldn't be found in the system.|

## DELETE /api/project/{id}
Deletes a project with a given `id`. Only the owner of the project can make such requests.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Project deleted from system. Project info returned with response body.|
|401|Not authenticated.|
|404|Project couldn't be found in the system.|

## GET /api/project
Gets all projects saved on the system.
#### Request headers
None required.
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Projects sent with response body. If no projects are found, an empty array is returned.|

## POST /api/project/join/{projectID}
Adds a member to a project with `projectID`. The member that's to be added is the one that's making the request as long as they pass through authentication with their JWT token.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Account has been added to the project.|
|400|This response is sent when the owner of the project tries to join the project as a member. That's not allowed.|
|403|The permissions of the project don't allow the user to join it.|
|409|The account is already a member of the project.|

## POST /api/project/leave/{projectID}
The member that's already been authenticated leaves a project with `projectID`.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
None required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Operation finished successfuly.|
|400|If the owner of the project is making the request, the server will deny it. There must always be an owner in the project. Transfer ownership first.|
|403|The authenticated account isn't a member of the project with `projectID`|
|404|A project with `projectID` wasn't found.|