# Update a user's info

**URL** : `/v1/users/:id`

**Method** : `PUT`

**Auth required** : NO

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

| http code | content-type        | response                                                                                                                                                 |
|-----------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `200`     | `application/json`  | `{"id":5,"name":"Changed Name","email":"change@sa.gov.au","role":"admin","createdAt":"2024-03-28T21:14:17.000Z","updatedAt":"2024-03-28T21:14:24.871Z"}` |
| `400`     | `application/json`  | `{'message': 'Name, email, role, or password are required'}`                                                                                             |
| `404`     | `application/json`  | `{'message': 'User not found'}`                                                                                                                          |
| `500`     | `application/json`  | `{"message": "Internal Server Error"}`                                                                                                                   |

## Request example

```shell
curl --request PUT \
  --url https://api.example.com/v1/users/5 \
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
  "createdAt": "2024-03-28T21:14:17.000Z",
  "updatedAt": "2024-03-28T21:14:24.871Z"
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