Documentation for internal API at launch. Since it is private, the only auth method supported is cookie-based Rails sessions. All responses are in JSON.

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

## Authenticated
### POST /logout
Parameters:
* csrf_token

Return:
* 200 OK: User logged out.
