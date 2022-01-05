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


## `Direct Messages`


