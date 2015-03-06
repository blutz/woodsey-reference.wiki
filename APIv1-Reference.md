Documentation for internal API at launch. Since it is private, the only auth method supported is cookie-based Rails sessions. All responses are in JSON.  Unless a response body is needed, one will not be sent.

The status options are:
* 'ok'
* 'error'

The API base URL is `/api/`

Simple errors are reported with just a message:

    { status: 'error', message: 'User is already logged in' }

Form validation errors are reported like this:

    { status: 'error', messages: { program_id: ['must not be blank'] } }

_(asterisk denotes optional parameter)_

## Non-Authenticated

### POST /user/login
Parameters:
* csrf_token
* username
* password

Return:
* 200 OK: User logged in (sets cookies)
* 400 Bad Request: User is already logged in.
* 401 Unauthorized: Username/password don't match.

### POST /user/new
Parameters:
* csrf_token
* email
* password
* camp_name

Return
* 200 OK: User account created. (This does *not* log the user in; call /user/login for that)
* 400 Bad Request: Something was wrong with the fields submitted and the account was *not* created.

### GET /user/valid-email
Parameters:
* username

Return
* 200 OK: Returns a JSON like: `{status: 'ok', valid: true}`

### GET /session/verify-access-token
Parameters:
* access_code

Return:
* 200 OK: Access code is valid. Returns a JSON like `{status: 'ok', session_name: 'Session 6, 2015: Health & Fitness'}`
* 404 Not Found: Access code is missing or invalid

## Authenticated
All of the below will return 403 Forbidden if accessed while not logged in.

### POST /logout
Parameters:
* csrf_token

### GET /user/[user_id]?
If permissions allow, `email` will also be returned in the JSON. If user_id is omitted, it will assume the user_id of the current user.

Return:
* 200 OK: Returns user information: 
```
{status: 'ok', user: {user_id: 1, camp_name: "Donner", sessions: [{session_id: 2, session_name: "Session 6", cogroup_id: 3}, {...}]}}
```
* 404 Not Found: No user exists with the specified user_id

### GET /session/[session_id]/users
Return:
* 200 OK: Returns a JSON array of users (user object returned is the same as in GET /user/[user_id]): `{status: 'ok', users: [{...}]}`

Return:
* 200 OK: User logged out.

### GET /session/[session_id]
Return:
* 200 OK: Returns a JSON of session information: `{status: 'ok', session: {session_id: 2, session_name: "Session 6", cogroups: [1, 5, 3, 8, ...], users: [6, 4, 25, 86, 2, 64, ...]}}`
* 404 Not Found: No session exists with the specified session_id

