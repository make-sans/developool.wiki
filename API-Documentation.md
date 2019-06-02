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
|403|The account ins't an admin account.|

## POST /api/register
Tries to register an account on the system.
#### Request headers
No headers required.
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
No request body required.
#### Request body
No headers required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Account has been verified successfuly. User can now login.|
|400|The account has already been verified.|
|404|The `token` provided doesn't exist.|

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
|403|Email hasn't been verified.|

## GET /api/auth/user
Checks the token sent with the request and returns the account info **EXCEPT** the password or the password hash.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
No request body required.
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
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
No request body required.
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
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Project found and returned in response body.|
|404|Project couldn't be found in the system.|

## GET /api/project/
Returns all projects saved, filters may be applied to this query.
#### Request headers
No headers required.
#### Request parameters
Parameters sent with the url query itself.

|Name|Type|Description|
|----|----|-----------|
|[title]|string|The title of the project the user is trying to find. This can be a part of a title. It is case sensitive.|
|[public]|boolean|If the project to find should be public or not. NOTE: The private parameter will always take over if both are present.|
|[private]|boolean|If the project to find should be private or not. NOTE: The private parameter will alwasy take over the public parameter if both are present.|
|[skills]|array|The skills that are required for the projects to have.|
|[interests]|array|The interests that are required for the projects to have.|

#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Projects send with response body.|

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
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Project deleted from system. Project info returned with response body.|
|401|Not authenticated.|
|404|Project couldn't be found in the system.|

## POST /api/project/join/{projectID}
Adds a member to a project with `projectID`. The member that's to be added is the one that's making the request as long as they pass through authentication with their JWT token.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Account has been added to the project.|
|400|This response is sent when the owner of the project tries to join the project as a member. That's not allowed.|
|401|Not authenticated.|
|403|The permissions of the project don't allow the user to join it.|
|404|Project with that `projectID` doesn't exist.|
|409|The account is already a member of the project.|

## POST /api/project/leave/{projectID}
The member that's already been authenticated leaves a project with `projectID`.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Operation finished successfuly.|
|400|If the owner of the project is making the request, the server will deny it. There must always be an owner in the project. Transfer ownership first.|
|401|Not authenticated.|
|403|The authenticated account isn't a member of the project with `projectID`|
|404|A project with `projectID` wasn't found.|

# Profiles

## GET /api/profile/
Get the account's profile information.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Profile returned with response body.|
|401|Not authenticated.|
|404|Profile doens't exist yet.|

## GET /api/profile/{accountID}
Get the profile of the account with `accountID`.
#### Request headers
No headers required.
#### Request body
No request body required.
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Profile returned with response body.|
|400|The account was found, however the profile connected to the account hasn't been populated yet.|
|404|An account with `accountID` wasn't found.|

## POST /api/profile
Creates and populates a profile for the authenticated account.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
Not a single field is required in the request body.

Type: `application/json`

Fields:

|Name|Type|Description|
|----|----|-----------|
|firstName|string|Your first name.|
|lastName|string|Your last name.|
|interests|array|An array with your interests.|
|skills|array|An array with your skills.|
|education|array|Education objects. They are described below.|
|pastExperience|array|PastExperience objects. They are described below.|
|github|string|Your github profile link.|
|facebook|string|Your facebook profile link.|
|linkedin|string|Your linkedIn profile link.|
|twitter|string|Your twitter profile link.|
|instagram|string|Your instagram profile link.|

Education objects:

|Name|Type|Description|
|----|----|-----------|
|instituteName|string|The name of the institution that you've studied in.|
|degree|string|The degree that you've accomplished there.|
|fieldOfStudy|string|The main field of study in the education.|
|fromDate|date|When was the education started.|
|endDate|date|When did the education complete.|
|description|string|A small description about the education.|

Past Expereiences:

|Name|Type|Description|
|----|----|-----------|
|company|string|The name of the company.|
|title|string|The title that you had while working there.|
|location|string|Where was it that you've worked.|
|fromDate|date|When did you start working.|
|endDate|date|When did you stop working.|
|description|string|A small description about the company/work.|

Example:
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "interests": ["cars", "games", "politics"],
  "skills": ["c++", "javascript", "c#"],
  "education": [
    {
      "instituteName": "MIT",
      "degree": "Bachelor",
      "fieldOfStudy": "Computer science",
      "fromDate": "2018-09-03T00:00:00.000Z",
      "endDate": "2020-01-30T00:00:00.000Z",
      "description": "A simple computer science course."
    },
    {... other educations ...}
  ],
  "pastExperience": [
    {
      "company": "60K",
      "title": "Thomas Cook Service Agent",
      "location": "Sofia, Bulgaria",
      "fromDate": "2018-04-02T00:00:00.000Z",
      "endDate": "2018-07-31T00:00:00.000Z",
      "description": "Helped out Thomas Cook's customers to make changes, cancel and book new holidays."
    },
    {... other past experiences ...}
  ],
  "github": "https://github.com/MyProfile",
  "facebook": "https://facebook.com/MyProfile",
  "linkedin": "https://linkedin.com/MYProfile",
  "twitter": "https://twitter.com/MyProfile",
  "instagram": "https://instagram.com/mYprofile"
}
```
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Profile created successfuly.|
|404|An account wasn't found.|
|409|Profile already exists for this account. Try updating instead.|

## PUT /api/profile
Updates the profile that's bound to the authenticated account.
#### Request headers
|Key|Value|Description|
|---|-----|-----------|
|`Authorization`|`TOKEN`|An authorization JWT token for an account that's registered on the system.|
#### Request body
Not a single field is required in the request body.

Type: `application/json`

Fields:

|Name|Type|Description|
|----|----|-----------|
|firstName|string|Your first name.|
|lastName|string|Your last name.|
|interests|array|An array with your interests.|
|skills|array|An array with your skills.|
|education|array|Education objects. They are described below.|
|pastExperience|array|PastExperience objects. They are described below.|
|github|string|Your github profile link.|
|facebook|string|Your facebook profile link.|
|linkedin|string|Your linkedIn profile link.|
|twitter|string|Your twitter profile link.|
|instagram|string|Your instagram profile link.|

Education objects:

|Name|Type|Description|
|----|----|-----------|
|instituteName|string|The name of the institution that you've studied in.|
|degree|string|The degree that you've accomplished there.|
|fieldOfStudy|string|The main field of study in the education.|
|fromDate|date|When was the education started.|
|endDate|date|When did the education complete.|
|description|string|A small description about the education.|

Past Expereiences:

|Name|Type|Description|
|----|----|-----------|
|company|string|The name of the company.|
|title|string|The title that you had while working there.|
|location|string|Where was it that you've worked.|
|fromDate|date|When did you start working.|
|endDate|date|When did you stop working.|
|description|string|A small description about the company/work.|

Example:
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "interests": ["cars", "games", "politics"],
  "skills": ["c++", "javascript", "c#"],
  "education": [
    {
      "instituteName": "MIT",
      "degree": "Bachelor",
      "fieldOfStudy": "Computer science",
      "fromDate": "2018-09-03T00:00:00.000Z",
      "endDate": "2020-01-30T00:00:00.000Z",
      "description": "A simple computer science course."
    },
    {... other educations ...}
  ],
  "pastExperience": [
    {
      "company": "60K",
      "title": "Thomas Cook Service Agent",
      "location": "Sofia, Bulgaria",
      "fromDate": "2018-04-02T00:00:00.000Z",
      "endDate": "2018-07-31T00:00:00.000Z",
      "description": "Helped out Thomas Cook's customers to make changes, cancel and book new holidays."
    },
    {... other past experiences ...}
  ],
  "github": "https://github.com/MyProfile",
  "facebook": "https://facebook.com/MyProfile",
  "linkedin": "https://linkedin.com/MYProfile",
  "twitter": "https://twitter.com/MyProfile",
  "instagram": "https://instagram.com/mYprofile"
}
```
#### Responses
|HTTP Status code|Description|
|----------------|-----------|
|200|Profile updated successfuly.|
|400|No profile created on this account. Try creating one instead.
|404|An account wasn't found.|