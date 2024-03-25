# CBMS REST API Documentation

API documents to facilitate Committee/Board Management System (CBMS) frontend and backend communications.

Where full URLs are provided in responses they will be rendered as if service is running on 'http://api.example.com'.

## Endpoints

### Login

This is an open endpoints require no Authentication.

~~* [Login](login.md) : `POST /v1/login`~~ considering using `/v1/auth/login`, `/v1/auth/logout` and `/v1/auth/refresh`, let me play with it first.

All other endpoints are closed and require a valid Token to be included in the header of the request. A Token can be
acquired from the Login view above.

### Users

Endpoints for viewing and manipulating the Accounts that the Authenticated User has permissions to access.

* [Get list of users](users/get.md) : `GET /v1/users`
* [Get a user by ID](users/userId/get.md) : `GET /v1/users/:userId`
* [Create a new user](users/post.md) : `POST /v1/users`
* [Update a user's info](users/userId/put.md) : `PUT /v1/users/:userId`
* [Delete a user by ID](users/userId/delete.md) : `DELETE /v1/users/:userId`

### Rooms

Endpoints for viewing and manipulating the Rooms list that the Authenticated User has permissions to access.

* [Get list of rooms](rooms/get.md) : `GET /v1/rooms`
* [Create a new room](rooms/post.md) : `POST /v1/rooms`
* [Update a room's info](rooms/roomId/put.md) : `PUT /v1/rooms/:roomId`
* [Delete a room by ID](rooms/roomId/delete.md) : `DELETE /v1/rooms/:roomId`

### Meetings

Endpoints for viewing and manipulating the Meetings that the Authenticated User has permissions to access.

* [Get list of meetings](meetings/get.md) : `GET /v1/meetings`
* [Get a meeting by ID](meetings/meetingId/get.md) : `GET /v1/meetings/:meetingId`
* [Create a new meeting](meetings/post.md) : `POST /v1/meetings`
* [Update a meeting's info](meetings/meetingId/put.md) : `PUT /v1/meetings/:meetingId`
* [Delete a meeting by ID](meetings/meetingId/delete.md) : `DELETE /v1/meetings/:meetingId`

### Agendas

TBD Sprint 2

## Reference

1. [REST API Documentation Templates](https://github.com/jamescooke/restapidocs)
2. [Example to create beautiful REST API docs in Markdown](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
3. [Auth0 Authentication API](https://auth0.com/docs/api/authentication)
4. [HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)