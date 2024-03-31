# Get a user by ID

**URL** : `/v1/users/:id`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

## Parameters

| name | type     | description |
|------|----------|-------------|
| `id` | required | User ID     |

## Responses

| http code | content-type        | response                               |
|-----------|---------------------|----------------------------------------|
| `200`     | `application/json`  | See below                              |
| `404`     | `application/json`  | `{'message': 'User not found'}`        |
| `500`     | `application/json`  | `{"message": "Internal Server Error"}` |

## Request example

```shell
curl --request GET \
  --url http://localhost:3000/v1/users/1 \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzExOTAzOTU3LCJleHAiOjE3MTE5MDQ4NTd9.PXOX0FeTLHkgcEVockcIjQwKZACI8vQs8kPiLRWSJkU'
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
  "createdAt": "2024-03-29T21:40:08.000Z",
  "updatedAt": "2024-03-31T16:52:37.000Z"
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