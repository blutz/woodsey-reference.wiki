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

### POST /login
Parameters:
* csrf_token
* username
* password

Return:
* 200 OK: User logged in (sets cookies)
* 400 Bad Request: User is already logged in.
* 401 Unauthorized: Username/password don't match.

### GET /verify-access-token
Parameters:
* csrf_token
* access_code

Return:
* 200 OK: Access code is valid. Returns a JSON like `{status: 'ok', session_name: 'Session 6, 2015: Health & Fitness'}`
* 404 Not Found: Access code is missing or invalid


## Authenticated
### POST /logout
Parameters:
* csrf_token

Return:
* 200 OK: User logged out.
