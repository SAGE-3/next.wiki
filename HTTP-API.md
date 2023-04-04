# Generic Non Auth Routes

These endpoints are publicly accessible and provide generic information about the server and access to files with a UUIDv5 token.

## Server Info

`/api/info`

`GET`
Will resposd with a JSON Object with the following information:

```
{
  serverName: // The name of the server.
  port: // The port the server is running on
  production: // Is this server a production or development server?
  version: // The version of the SAGE3 server code this server is running.
  logins: // The enabled login strategies this server is running. Ex. ("guest" | "google" | "cilogon" | "jwt")[]
  isSage3: // Is this a sage3 server? Used to verify the URL is a SAGE3 server incase you need to check before accessing.
}
```

## Server Time

`/api/time`

`GET`

Will responsd with a JSON object with the following information:

```
{
  epoch: // The Server's current time. Epoch time.
}
```


## Public Files
`/api/files/:id/:token`

`GET`

Acccess a file from the server's asset collection using the asset's ID and a  UUIDv5 token.

 ---


# Collections

## Applications

`/api/apps/`

## Assets

`/api/assets`

## Boards

`/api/boards`

## Message

`/api/message`

## Presence

`/api/presence`

## Rooms

`/api/rooms`

## Users

`/api/users`
