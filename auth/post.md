# Login

**URL** : `/v1/auth`

**Method** : `POST`

**Auth required** : NO

## Request Body

| name       | type     | description            |
|------------|----------|------------------------|
| `email`    | required | Valid email address    |
| `password` | required | Password in plain text |

## Responses

| http code | content-type       | response                                  |
|-----------|--------------------|-------------------------------------------|
| `200`     | `application/json` | Seem below                                |
| `400`     | `application/json` | `{"message":"Missing email or password"}` |
| `401`     | `application/json` | `{"message":"Invalid email or password"}` |
| `500`     | `application/json` | `{"message":"Internal Server Error"}`     |

## Request example

```shell
curl --request POST \
  --url https://api.fbi.com/v1/auth \
  --header 'Content-Type: application/json' \
  --data '{
  "email": "li@sa.gov.au",
  "password": "member123"
}'
```

## Response example

### Success Response

**Code** : `200 OK`

**Content example**

```json
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MiwiZW1haWwiOiJsaUBzYS5nb3YuYXUiLCJyb2xlIjoibWVtYmVyIiwiaWF0IjoxNzExOTAwMDM3LCJleHAiOjE3MTE5MDA5Mzd9.eJQnlzPkQWpQSND0JroFN0OCZlVlsjT9RPy1RGdnoNw"
```

**Decoded JWT**

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "id": 2,
    "role": "member",
    "iat": 1711900470,
    "exp": 1711901370
  }
}
```

### Error Response

#### Missing email or password

**Code** : `400 Bad Request`

**Content** :

```json
{
  "message": "Missing email or password"
}
```

#### Email is already registered

**Code** : `401 Unauthorized`

**Content** :

```json
{
  "message": "Invalid email or password"
}
```

#### Error login user

**Code** : `500 Internal Server Error`

**Content** :

```json
{
  "message": "Internal Server Error"
}
```