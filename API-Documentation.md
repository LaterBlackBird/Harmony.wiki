# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* An unregistered and unauthorized user can create an account, and then edit or delete that account.
  * `POST /api/users`
  * `PUT /api/users/:id`
  * `DELETE /api/users/:id`


* A registered but unauthorized user may log in.  A logged in user may log out.
  * `POST /api/sesssion`
  * `POST /api/users`
  * `DELETE /api/session`


## Servers
* A logged in user may create a server, edit a server that they have admin rights to, or delete a server that they have admin rights to.
  * `GET /api/servers`
  * `POST /api/servers`
  * `PUT /api/servers/:id`
  * `DELETE /api/servers/:id`

## Channels
* A logged in user that has admin rights to a server can create, edit, or delete a channel.
  * `GET /api/servers/:id/channels`
  * `POST /api/servers/:id/channels`
  * `PUT /api/channels/:id`
  * `DELETE /api/channels/:id`


## Messages
* A logged in user that belongs to a server can view all messages, create new messages, and edit or delete messages they have created.
  * `GET /api/channels/:id/messages`
  * `POST /api/channels/:id/messages`
  * `PUT /api/messages/:id`
  * `DELETE /api/messages/:id`


## Direct Messages
* A logged in user can view all direct messages, create new direct messages, and edit or delete direct messages they have created.
  * `GET /api/conversation/:id/direct_messages`
  * `POST /api/conversation/:id/direct_messages`
  * `PUT /api/direct_messages/:id`
  * `DELETE /api/direct_messages/:id`