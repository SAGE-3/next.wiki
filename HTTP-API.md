## `/api/info`

Provides generic information about the SAGE3 server.

### `GET`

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
      "logins": ["google", "cilogon", "guest", "jwt"],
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

## `/api/configuration`

Provides generic information about the SAGE3 server, but is behind authencation so provides a little more detail than `/api/info`

### `GET`

- Headers: `None required`
- Authentication: `Required`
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
      "logins": ["google", "cilogon", "guest", "jwt"],
      "isSage3": true,
      "namespace": "f44c0a66-f1d4-454a-b1ca-00a49782bc27",
      "token": "79602da798f32f1e",
      "admins": ["johedoe@gmail.com"]
    }
    ```
  - Response Fields:
    - serverName (`string`): The name of the server.
    - port (`number`): The port the server is running on.
    - production (`boolean`): Is this server a production or development server?
    - version (`string`): The version of the SAGE3 server code this server is running.
    - logins (`string[]`): The enabled login strategies this server is running. Ex. ("guest" | "google" | "cilogon" | "jwt")
    - isSage3 (`boolean`): Is this a sage3 server? Used to verify if URL is a SAGE3 server incase you need to check before accessing.
    - namespace (`string`): Namespace for signing uuid v5 keys.
    - token (`string`): Token to access JupyterLab.
    - admins (`string[]`): Array of user's who have admin rights. (emails)

## `/api/time`

Provides the current server time since epoch.

### `GET`

- Headers: `None required`
- Authentication: `None required`
- Query Parameters: `None required`
- Body: `None required`
- Response:
  - Status: `200`
  - Body:
    ```json
    {
      "epoch": 1680641516527
    }
    ```
  - Response Fields:
    - epoch (`number`): The Server's current time since epoch. (ms)

## `/api/files/:id/:token`

Acccess a file from the server's asset collection using the asset's ID and a UUIDv5 token.

### `GET`

- Route
  - id: The id of the file.
  - token: A UUIDv5 token.
- Headers: `None required`
- Authentication: `None required`
- Query Paramters: `None required`
- Body: `None required`
- Response:
  - Status: `200`
  - Response: The file

# Applications

The applications collections

## `/api/apps`

### `GET`

### `POST`

### `PUT`

### `DELETE`

# Assets

The assets collections

## `/api/assets`

### `GET`

### `POST`

### `PUT`

### `DELETE`

# Boards

The assets collections

## `/api/boards`

### `GET`

### `POST`

### `PUT`

### `DELETE`

# Message

The message collections

## `/api/message`

### `GET`

### `POST`

### `PUT`

### `DELETE`

# Presence

The presence collections

## `/api/presence`

### `GET`

### `POST`

### `PUT`

### `DELETE`

# Rooms

The rooms collections

## `/api/rooms`

### `GET`

### `POST`

### `PUT`

### `DELETE`

# Users

The users collections

## `/api/users`

### `GET`

### `POST`

### `PUT`

### `DELETE`
