# Get list of users

**URL** : `/v1/users`

**Method** : `GET`

**Auth required** : NO

## Responses

| http code | content-type              | response                               |
|-----------|---------------------------|----------------------------------------|
| `200`     | `application/json`        | See below                              |
| `404`     | `application/json`        | `{"message": "No users found"}`        |
| `500`     | `application/json`        | `{"message": "Internal Server Error"}` |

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
    "role": "admin",
    "createdAt": "2024-03-28T17:44:25.000Z",
    "updatedAt": "2024-03-28T17:44:25.000Z"
  },
  {
    "id": 2,
    "name": "Li Si",
    "email": "li@sa.gov.au",
    "role": "member",
    "createdAt": "2024-03-28T17:44:25.000Z",
    "updatedAt": "2024-03-28T17:44:25.000Z"
  },
  {
    "id": 3,
    "name": "Wang Wu",
    "email": "wang@sa.gov.au",
    "role": "member",
    "createdAt": "2024-03-28T17:44:25.000Z",
    "updatedAt": "2024-03-28T17:44:25.000Z"
  },
  {
    "id": 4,
    "name": "Zhao Liu",
    "email": "zhao@sa.gov.au",
    "role": "member",
    "createdAt": "2024-03-28T17:44:25.000Z",
    "updatedAt": "2024-03-28T17:44:25.000Z"
  }
]
```

### Error Response

#### No Users in database

**Code** : `404 Not Found`

**Content** :

```json
{
  "message" : "No users found"
}
```

#### Error fetching users

**Code** : `500 Internal Server Error`

**Content** :

```json
{
  "message" : "Internal Server Error"
}
```