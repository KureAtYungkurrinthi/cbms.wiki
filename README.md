# ~~CBMS REST API Documentation~~ DEPRECATED, future API References will be on Postman instead: https://cbms-backend.postman.co/workspace/CBMS-Backend-API~6f2d4e63-acab-4f64-8a1f-24e136e16652/overview

~~API documents to facilitate Committee/Board Management System (CBMS) frontend and backend communications.~~

~~Where full URLs are provided in responses they will be rendered as if service is running on 'https://api.fbi.com'.~~

## Endpoints

### Login

This is an open endpoints require no Authentication.

* [Login](auth/post.md): `POST /v1/auth`
* [Refresh token](auth/get.md): `GET /v1/auth`
* [Logout](auth/delete.md): `DELETE /v1/auth`

All other endpoints are closed and require a valid access token to be included in the header of the request. Access
Tokens and Refresh Tokens can be acquired from the Login view above. Access Tokens are expired every 15 minutes, and
Refresh Tokens are expired every day. You can obtain a new Access Token by attaching a valid Refresh Token to the
Refresh Token view above, or revoke both tokens via the Logout view.

### Users

Endpoints for viewing and manipulating the accounts that the Authenticated User has permissions to access.

* [Get list of users](users/get.md): `GET /v1/users`
* [Get a user by ID](users/id/get.md): `GET /v1/users/:id`
* [Create a new user](users/post.md): `POST /v1/users`
* [Update a user's info](users/id/put.md): `PUT /v1/users/:id`
* [Delete a user by ID](users/id/delete.md): `DELETE /v1/users/:id`

### Rooms

Endpoints for viewing and manipulating the Rooms list that the Authenticated User has permissions to access.

* [Get list of rooms](rooms/get.md): `GET /v1/rooms`
* [Create a new room](rooms/post.md): `POST /v1/rooms`
* [Update a room's info](rooms/id/put.md): `PUT /v1/rooms/:id`
* [Delete a room by ID](rooms/id/delete.md): `DELETE /v1/rooms/:id`

### Meetings

Endpoints for viewing and manipulating the Meetings that the Authenticated User has permissions to access.

* [Get list of meetings](meetings/get.md): `GET /v1/meetings`
* [Get a meeting by ID](meetings/id/get.md): `GET /v1/meetings/:id`
* [Create a new meeting](meetings/post.md): `POST /v1/meetings`
* [Update a meeting's info](meetings/id/put.md): `PUT /v1/meetings/:id`
* [Delete a meeting by ID](meetings/id/delete.md): `DELETE /v1/meetings/:id`

### Agendas

TBD Sprint 2

## Reference

1. [REST API Documentation Templates](https://github.com/jamescooke/restapidocs)
2. [Example to create beautiful REST API docs in Markdown](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
3. [Auth0 Authentication API](https://auth0.com/docs/api/authentication)
4. [HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)