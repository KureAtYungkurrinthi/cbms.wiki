# Login

Used to collect a Token for a registered User.

**URL** : `/v1/login`

**Method** : `POST`

**Auth required** : NO

## Parameters

| name        |  type     | description            |
|-------------|-----------|------------------------|
| `email`     |  required | Valid email address    |
| `password`  |  required | Password in plain text |

## Responses

| http code | content-type              | response                                                                              |
|-----------|---------------------------|---------------------------------------------------------------------------------------|
| `200`     | `application/json`        | `{"token": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d"}`                               |
| `400`     | `application/json`        | `{"error": "invalid_request", "error_description": "missing username parameter"}`     |
| `401`     | `application/json`        | `{"error": "invalid_user_password", "error_description": "Wrong email or password."}` |


## Request example

```json
{
    "email": "johnsmith@sa.gov.au",
    "password": "abcd1234"
}
```

## Response example

### Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "token": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d"
}
```

### Error Response

#### Missing parameter or in wrong format

**Code** : `400 Bad Request`

**Content** :

```json
{
  "error": "invalid_request", 
  "error_description": "missing password parameter."
}
```

#### If 'username' and 'password' combination is wrong

**Code** : `401 Unauthorized`

**Content** :

```json
{
  "error": "invalid_user_password", 
  "error_description": "Wrong email or password."
}
```