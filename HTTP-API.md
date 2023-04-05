# Info

Provides generic information about the SAGE3 server.

## `GET`

**`/api/info`**

- Request
  - No fields required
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
    - serverName (`string`): The name of the server.
    - port (`number`): The port the server is running on.
    - production (`boolean`): Is this server a production or development server?
    - version (`string`): The version of the SAGE3 server code this server is running.
    - logins (`string[]`): The enabled login strategies this server is running. Ex. ("guest" | "google" | "cilogon" | "jwt")
    - isSage3 (`boolean`): Is this a sage3 server? Used to verify if URL is a SAGE3 server incase you need to check before accessing.

# Configuration

Provides generic information about the SAGE3 server, but unlike the `info` endpoint this requires `credentials` since it provides more information.

## `GET`

**`/api/configuration`**

- Request
  - credentials: `Required`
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
    - serverName (`string`): The name of the server.
    - port (`number`): The port the server is running on.
    - production (`boolean`): Is this server a production or development server?
    - version (`string`): The version of the SAGE3 server code this server is running.
    - logins (`string[]`): The enabled login strategies this server is running. Ex. ("guest" | "google" | "cilogon" | "jwt")
    - isSage3 (`boolean`): Is this a sage3 server? Used to verify if URL is a SAGE3 server incase you need to check before accessing.
    - namespace (`string`): Namespace for signing uuid v5 keys.
    - token (`string`): Token to access JupyterLab.
    - admins (`string[]`): Array of user's who have admin rights. (emails)

# Time

Provides the current server time since epoch.

## `GET`

**`/api/time`**

- Request
  - No fields required
- Response:

  - Body:

    ```json
    {
      "epoch": 1680641516527
    }
    ```

    - epoch (`number`): The Server's current time since epoch. (ms)

# Files

Acccess a file from the server's asset collection using the asset's ID and a UUIDv5 token.

## `GET`

**`/api/files/:id/:token`**

- Route
  - id: The id of the file.
  - token: A UUIDv5 token.
- Request
  - No fields required
- Response:
  - Status: `200`
  - Response: The file requested.

# Collections

The various collections within SAGE3.

The SBDocument is the Document within the actual database. The various collections have their own `types` and are on the `data` property.

```typescript
type SBDocument<Type extends SBJSON> = {
  _id: string;
  _createdAt: number;
  _createdBy: string;
  _updatedAt: number;
  _updatedBy: string;
  data: Type;
};
```

## Applications

The applications collections.

```typescript
type AppSchema = {
  title: string;
  roomId: string;
  boardId: string;
  position: Position;
  size: Size;
  rotation: Rotation;
  type: AppName;
  state: AppState;
  raised: boolean;
};
```

### `POST`

**`/api/apps`**

- Request
  - credentials: `Required`
  - headers:
    ```json
    {
      "Accept": "application/json",
      "Content-Type": "application/json"
    }
    ```
  - body: `AppSchema` OR `{"batch": AppSchema[]}`
- Response:
  - Status: `200`
  - Body:
    ```json
    {
      "success": true,
      "message": "Successfully created documents.",
      "data":
        [
          {
            "_id": "5cbfca4c-3636-47a7-a368-57ebe7443818",
            "_createdAt": 1680553407429,
            "_createdBy": "d725ada3-cb66-4536-aef0-186f0dcae6ab",
            "_updatedAt": 1680553407429,
            "_updatedBy": "d725ada3-cb66-4536-aef0-186f0dcae6ab",
            "data": SBDocument<AppSchema>[],
          }
        ]
    }
    ```
    - success (`boolean`): True if the post was successful.
    - message (`number`): A message about the success of the operation or why it failed.
    - data (`SBDocument<AppSchema>[]`): An array of the newly added documents.

### `GET`

**`/api/apps`**

**`/api/apps/:id`**

### `PUT`

**`/api/apps`**

**`/api/apps/:id`**

### `DELETE`

**`/api/apps`**

**`/api/apps/:id`**
