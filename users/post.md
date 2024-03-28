# Create a new user

**URL** : `/v1/users`

**Method** : `POST`

**Auth required** : NO

## Request Body

| name       |  type    | description            |
|------------|----------|------------------------|
| `name`     | required | User full name         |
| `email`    | required | Valid email address    |
| `role`     | required | "admin" or "member"    |
| `password` | required | Password in plain text |

## Responses

| http code | content-type        | response                                                                                                                                           |
|-----------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `201`     | `application/json`  | `{"createdAt":"2024-03-28T20:50:06.670Z","updatedAt":"2024-03-28T20:50:06.672Z","id":6,"name":"New User","role":"member","email":"new@sa.gov.au"}` |
| `400`     | `application/json`  | `{'message': 'Name, email, role, and password are required'}`                                                                                      |
| `409`     | `application/json`  | `{'message': 'Email is already registered'}`                                                                                                       |
| `500`     | `application/json`  | `{"message": "Internal Server Error"}`                                                                                                             |

## Request example

```json
{
  "name" : "New User",
  "email" : "new@sa.gov.au",
  "role" : "member",
  "password" : "p@ssw0rd"
}
```

## Response example

### Success Response

**Code** : `201 Created`

**Content example**

```json
{
  "createdAt": "2024-03-28T20:50:06.670Z",
  "updatedAt": "2024-03-28T20:50:06.672Z",
  "id": 6,
  "name": "New User",
  "role": "member",
  "email": "new@sa.gov.au"
}
```

### Error Response

#### Missing any of name, email, role, or password in request body

**Code** : `400 Bad Request`

**Content** :

```json
{
  "message" : "Name, email, role, and password are required"
}
```

#### Email is already registered

**Code** : `409 Conflict`

**Content** :

```json
{
  "message" : "Email is already registered"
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