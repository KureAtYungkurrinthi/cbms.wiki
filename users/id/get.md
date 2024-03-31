# Get a user by ID

**URL** : `/v1/users/:id`

**Method** : `GET`

**Auth required** : NO

## Parameters

| name | type     | description |
|------|----------|-------------|
| `id` | required | User ID     |

## Responses

| http code | content-type        | response                                                                                                                                             |
|-----------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `200`     | `application/json`  | `{"id":1,"name":"Zhang San","email":"zhang@sa.gov.au","role":"admin","createdAt":"2024-03-28T17:44:25.000Z","updatedAt":"2024-03-28T17:44:25.000Z"}` |
| `404`     | `application/json`  | `{'message': 'User not found'}`                                                                                                                      |
| `500`     | `application/json`  | `{"message": "Internal Server Error"}`                                                                                                               |

## Request example

```shell
curl --request GET --url https://api.example.com/v1/users/1
```

## Response example

### Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 1,
  "name": "Zhang San",
  "email": "zhang@sa.gov.au",
  "role": "admin",
  "createdAt": "2024-03-28T17:44:25.000Z",
  "updatedAt": "2024-03-28T17:44:25.000Z"
}
```

### Error Response

#### User not found by this ID

**Code** : `404 Not Found`

**Content** :

```json
{
  "message" : "User not found"
}
```

#### Error fetching user by ID

**Code** : `500 Internal Server Error`

**Content** :

```json
{
  "message" : "Internal Server Error"
}
```