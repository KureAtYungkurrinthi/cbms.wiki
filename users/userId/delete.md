# Update a user's info

**URL** : `/v1/users/:id`

**Method** : `DELETE`

**Auth required** : NO

## Parameters

| name | type     | description |
|------|----------|-------------|
| `id` | required | User ID     |

## Responses

| http code | content-type        | response                                                                                                                                                                                                                                                                                                                                     |
|-----------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `200`     | `application/json`  | `{"id":5,"name":"Changed Name","email":"change@sa.gov.au","role":"admin","hash":"24b67f19d7579603d95289b575b83ad061bb7d89d580500a2480d95ad38e5e7e8e593baac072399ebda0f4db40c33faba6a2abf2095dc19bf05e32f6f0b0f269","salt":"d557781a904ca13a19d15ee8b88db0f9","createdAt":"2024-03-28T21:14:17.000Z","updatedAt":"2024-03-28T21:14:24.000Z"}` |
| `404`     | `application/json`  | `{"message": "User not found"}`                                                                                                                                                                                                                                                                                                              |
| `500`     | `application/json`  | `{"message": "Internal Server Error"}`                                                                                                                                                                                                                                                                                                       |

## Request example

```shell
curl --request DELETE --url https://api.example.com/v1/users/5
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
  "hash": "24b67f19d7579603d95289b575b83ad061bb7d89d580500a2480d95ad38e5e7e8e593baac072399ebda0f4db40c33faba6a2abf2095dc19bf05e32f6f0b0f269",
  "salt": "d557781a904ca13a19d15ee8b88db0f9",
  "createdAt": "2024-03-28T21:14:17.000Z",
  "updatedAt": "2024-03-28T21:14:24.000Z"
}
```

### Error Response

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