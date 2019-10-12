This backend does not accept HTTP get requests with specific endpoints. It is realized with websockets and "commands". Some examples for basic commands are:
- login
- fetchgames
- join
- creategame

All of them can be send to the backend and run a specific function (as soon as the user is logged in). The user can log in via Googles' OAuth 2.0. 

## Protocol
In order to successfully communicate with the server it is important to use follow json schema as websocket message.
```json
{
  "command": "join",
  "args": {
    "gameId": "16bf0c6bf-c582-4f7c-890c-5d3ce2fde4f9" 
  }
}
```