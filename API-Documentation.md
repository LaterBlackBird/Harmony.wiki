# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Servers
* A logged in user may create a server, edit a server that they have admin rights to, or delete a server that they have admin rights to.
  * `POST /api/servers/:id`
  * `PUT /api/servers/:id`
  * `DELETE /api/servers/:id`

## Channels
* A logged in user that has admin rights to a server can create, edit, or delete a channel.
  * `POST /api/channels/:id`
  * `PUT /api/channels/:id`
  * `DELETE /api/channels/:id`


## Messages
* `POST /channels/:id/messages`



* `PUT /messages/:id`
* `DELETE /messages/:id`
## Direct Messages