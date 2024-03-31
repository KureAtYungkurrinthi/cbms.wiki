# Get list of users

**URL** : `/v1/users`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

## Responses

| http code | content-type       | response                                                  |
|-----------|--------------------|-----------------------------------------------------------|
| `200`     | `application/json` | See below                                                 |
| `401`     | `application/json` | `{"message":"Authorization header missing or malformed"}` |
| `404`     | `application/json` | `{"message":"No users found"}`                            |
| `500`     | `application/json` | `{"message":"Internal Server Error"}`                     |

## Request example

```shell
curl --request GET \
  --url https://api.fbi.com/v1/users \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Miwicm9sZSI6Im1lbWJlciIsImlhdCI6MTcxMTkwMzM4OCwiZXhwIjoxNzExOTA0Mjg4fQ.jeiU4ex7JBT2Jhnn2Tq8rXUWPuEUWath0nG73IyHc8U'
```

## Response example

### Success Response

**Code** : `200 OK`

**Content example**

```json
[
  {
    "id": 1,
    "name": "Zhang San",
    "email": "zhang@sa.gov.au",
    "role": "admin"
  },
  {
    "id": 2,
    "name": "Li Si",
    "email": "li@sa.gov.au",
    "role": "member"
  },
  {
    "id": 3,
    "name": "Wang Wu",
    "email": "wang@sa.gov.au",
    "role": "member"
  },
  {
    "id": 4,
    "name": "Zhao Liu",
    "email": "zhao@sa.gov.au",
    "role": "member"
  }
]
```

### Error Response

#### Authorization header missing or malformed

**Code** : `401 Unauthorized`

**Content** :

```json
{
  "message": "Authorization header missing or malformed"
}
```

#### No Users in database

**Code** : `404 Not Found`

**Content** :

```json
{
  "message": "No users found"
}
```

#### Error fetching users

**Code** : `500 Internal Server Error`

**Content** :

```json
{
  "message": "Internal Server Error"
}
```