# Update a user's info

**URL** : `/v1/users/:id`

**Method** : `PUT`

**Auth required** : YES

**Permissions required** : Must be same user or belongs to `admin` role

## Parameters

| name | type     | description |
|------|----------|-------------|
| `id` | required | User ID     |

## Request Body

| name       | type     | description            |
|------------|----------|------------------------|
| `name`     | optional | User full name         |
| `email`    | optional | Valid email address    |
| `role`     | optional | "admin" or "member"    |
| `password` | optional | Password in plain text |

## Responses

| http code | content-type       | response                                                     |
|-----------|--------------------|--------------------------------------------------------------|
| `200`     | `application/json` | See below                                                    |
| `400`     | `application/json` | `{"message": "Name, email, role, or password are required"}` |
| `403`     | `application/json` | `{"message": "Members can only update their own details"}`   |
| `404`     | `application/json` | `{"message": "User not found"}`                              |
| `500`     | `application/json` | `{"message": "Internal Server Error"}`                       |

## Request example

```shell
curl --request PUT \
  --url https://api.fbi.com/v1/users/5 \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzExOTA0ODkxLCJleHAiOjE3MTE5MDU3OTF9.NCzsWPaHw9ji_st7xV95g8NpELcFqdD6Wu_WqZsHIUg' \
  --header 'Content-Type: application/json' \
  --data '{
  "name" : "Changed Name",
  "email" : "change@sa.gov.au",
  "role" : "admin",
  "password" : "p@ssw0rd"
}'
```

## Response example

### Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "name": "Changed Name",
  "email": "change@sa.gov.au",
  "role": "admin",
  "createdAt": "2024-03-31T16:52:52.000Z",
  "updatedAt": "2024-03-31T17:08:19.184Z"
}
```

### Error Response

#### Missing all of name, email, role, or password in request body

**Code** : `400 Bad Request`

**Content** :

```json
{
  "message" : "Name, email, role, or password are required"
}
```

#### User doesn't belong to 'admin' role and is attempting to edit other's profile

**Code** : `403 Forbidden`

**Content** :

```json
{
  "message": "Members can only update their own details"
}
```

#### User not found by provided ID

**Code** : `404 Not Found`

**Content** :

```json
{
  "message" : "User not found"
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