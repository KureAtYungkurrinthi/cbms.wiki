# Update a user's info

**URL** : `/v1/users/:id`

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : Must be same user or belongs to `admin` role

## Parameters

| name | type     | description |
|------|----------|-------------|
| `id` | required | User ID     |

## Responses

| http code | content-type       | response                                                   |
|-----------|--------------------|------------------------------------------------------------|
| `200`     | `application/json` | See below                                                  |
| `403`     | `application/json` | `{"message": "Members can only delete their own details"}` |
| `404`     | `application/json` | `{"message": "User not found"}`                            |
| `500`     | `application/json` | `{"message": "Internal Server Error"}`                     |

## Request example

```shell
curl --request DELETE \
  --url https://api.fbi.com/v1/users/5 \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzExOTA0ODkxLCJleHAiOjE3MTE5MDU3OTF9.NCzsWPaHw9ji_st7xV95g8NpELcFqdD6Wu_WqZsHIUg'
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
  "hash": "450ff3a607a50185e29674a74c845ffe9ca7d10cf6a5b89f00eb2715666df4440027a29b5bdf36279ff4214a855d2506953991002d925657a8b5e7470fb4080c",
  "salt": "04a839103a66e4a025617e78742e95d0",
  "token": null,
  "createdAt": "2024-03-31T16:52:52.000Z",
  "updatedAt": "2024-03-31T17:08:19.000Z"
}
```

### Error Response

#### User doesn't belong to 'admin' role and is attempting to delete other's profile

**Code** : `403 Forbidden`

**Content** :

```json
{
  "message": "Members can only delete their own details"
}
```

#### User not found by provided ID

**Code** : `404 Not Found`

**Content** :

```json
{
  "message": "User not found"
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