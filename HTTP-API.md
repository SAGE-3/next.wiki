# HTTP API

These endpoints are publicly accessible and provide generic information about the server and access to files with a UUIDv5 token.

---
## Endpoint: `/api/info`

Provides generic information about the SAGE3 server.

### HTTP Method: `GET`

- Headers: `None required`
- Authentication: `None required`
- Query Paramters: `None required`
- Body: `None required`
- Response:
  - Body:
    ```json
    {
      "serverName": "Chicago",
      "port": 443,
      "production": true,
      "version": "1.0.0-beta.2",
      "logins": [
        "google",
        "cilogon",
        "guest",
        "jwt"
      ],
      "isSage3": true
    }
    ```
  - Response Fields:
    - serverName (`string`): The name of the server.
    - port (`number`): The port the server is running on.
    - production (`boolean`): Is this server a production or development server?
    - version (`string`): The version of the SAGE3 server code this server is running.
    - logins (`string[]`): The enabled login strategies this server is running. Ex. ("guest" | "google" | "cilogon" | "jwt")
    - isSage3 (`boolean`): Is this a sage3 server? Used to verify if URL is a SAGE3 server incase you need to check before accessing.

---
## Endpoint: `/api/time`

Provides the current server time since epoch.

### HTTP Method: `GET`

- Headers: `None required`
- Authentication: `None required`
- Query Parameters: `None required`
- Body: `None required`
- Response:
  - Status: `200`
  - Body:
    ```json
     {
       epoch: 1680640733918
     }
    ```
  - Response Fields:
    - epoch (`number`): The Server's current time since epoch. (ms)

---

### Public Files

`/api/files/:id/:token`

`GET`

Acccess a file from the server's asset collection using the asset's ID and a UUIDv5 token.

---

## Collections

### Applications

`/api/apps/`

### Assets

`/api/assets`

### Boards

`/api/boards`

### Message

`/api/message`

### Presence

`/api/presence`

### Rooms

`/api/rooms`

### Users

`/api/users`
