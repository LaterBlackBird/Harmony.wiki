# Database Schema

## `Users`
| Data field | Data type | Details |
|---	|---	|---    |
| id | int | not null, primary key |
| full_name | varchar | not null |
|  email | email  | not null |
| username  | varchar  | not null |
| password | varchar | not null |
| last_visited  | varchar  | |

## `Servers`
| Data field | Data type | Details |
|---	|---	|---    |
| id | int | not null, primary key |
| server_name  | varchar  | not null |
| server_image  | varchar  |  |

## `Servers Members`
| Data field  	|  Data type 	|  Details	|
|---	|---	|---	|
|userId   	|  int 	|   not null, primary key	|
|  serverId 	|  int 	|   not null, primary key	|
* userId references Users id
* serverId references Servers id

## `Servers Admin`
| Data field  	|  Data type 	|  Details	|
|---	|---	|---	|
|userId   	|  int 	|   not null, primary key	|
|  serverId 	|  int 	|   not null, primary key	|
* userId references Users id
* serverId references Servers id

## `Channels`
| Data field  	|  Data type 	|  Details	|
|---	|---	|---	|
|   id	|  int 	|  not null, primary key 	|
|   channel_name	|   varchar	|   not null	|
|   serverId	|   int	|  not null 	|
* serverId references Servers id

## `Messages`
| Data field  	|  Data type 	|  Details	|
|---	|---	|---	|
|   id	|  int 	|  not null, primary key 	|
|   content	|   varchar	|   not null	|
|   userId	|   int	|   not null	|
|   channelId	|   int	|   not null	|
* userId references Users id
* channelId references Channels id

## `Conversations`
| Data field  	|  Data type 	|  Details	|
|---	|---	|---	|
|   id	|  int 	|  not null, primary key 	|
|   toUserId	|   int	|   not null	|
|   fromUserId	|   int	|   not null	|
* toUserId references Users id
* fromUserId references Users id

## `Direct Messages`
| Data field  	|  Data type 	|  Details	|
|---	|---	|---	|
|   id	|  int 	|  not null, primary key 	|
|   content	|   varchar	|   not null	|
|   userId	|   int	|   not null	|
|   conversationId	|   int	|   not null	|
* userId references Users id
* conversationId references Conversations id

