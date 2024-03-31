# Refresh token

**URL** : `/v1/auth`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

## Request

A cookie with JWT refresh token must be attached to your request, for example:

```cookie
#HttpOnly_localhost     FALSE   /       FALSE   1711988305      jwt     eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Miwicm9sZSI6Im1lbWJlciIsImlhdCI6MTcxMTkwMTkwNSwiZXhwIjoxNzExOTg4MzA1fQ.n5GcJ_7_BVFm8eCf1QdgKgZXfyVTS4GTRGIWW2-2oH4
```

## Responses

| http code | content-type       | response                                  |
|-----------|--------------------|-------------------------------------------|
| `200`     | `application/json` | Seem below                                |
| `401`     | `application/json` | `{"message":"No refresh token provided"}` |
| `403`     | `application/json` | `{"message":"Invalid refresh token"}`     |
| `500`     | `application/json` | `{"message":"Internal Server Error"}`     |

## Request example

```shell
curl --request GET \
  --url https://api.fbi.com/v1/auth
```

## Response example

### Success Response

**Code** : `200 OK`

**Content example**

```json
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Miwicm9sZSI6Im1lbWJlciIsImlhdCI6MTcxMTkwMjE3MywiZXhwIjoxNzExOTAzMDczfQ.-KrtyanEgvdtifPPEeZh_xBFB43BL3VUyDrQWMY13G4"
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
    "iat": 1711902173,
    "exp": 1711903073
  }
}
```

### Error Response

#### No refresh token provided in cookie

**Code** : `401 Unauthorized`

**Content** :

```json
{
  "message": "No refresh token provided"
}
```

#### Invalid refresh token

**Code** : `403 Forbidden`

**Content** :

```json
{
  "message": "Invalid refresh token"
}
```

#### Error refresh access token

**Code** : `500 Internal Server Error`

**Content** :

```json
{
  "message": "Internal Server Error"
}
```