# Logout

**URL** : `/v1/auth`

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : None

## Request

A cookie with JWT refresh token must be attached to your request, for example:

```cookie
#HttpOnly_localhost     FALSE   /       FALSE   1711988305      jwt     eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Miwicm9sZSI6Im1lbWJlciIsImlhdCI6MTcxMTkwMTkwNSwiZXhwIjoxNzExOTg4MzA1fQ.n5GcJ_7_BVFm8eCf1QdgKgZXfyVTS4GTRGIWW2-2oH4
```

## Responses

| http code | content-type       | response                              |
|-----------|--------------------|---------------------------------------|
| `200`     | `text/plain`       | OK                                    |
| `204`     |                    |                                       |
| `403`     | `application/json` | `{"message":"Invalid refresh token"}` |
| `500`     | `application/json` | `{"message":"Internal Server Error"}` |

## Request example

```shell
curl --request DELETE \
  --url https://api.fbi.com/v1/auth
```

## Response example

### Success Response

**Code** : `200 OK`

### Error Response

#### No refresh token provided in cookie

**Code** : `204 No Content`

#### Invalid refresh token

**Code** : `403 Forbidden`

**Content** :

```json
{
  "message": "Invalid refresh token"
}
```

#### Error logout

**Code** : `500 Internal Server Error`

**Content** :

```json
{
  "message": "Internal Server Error"
}
```