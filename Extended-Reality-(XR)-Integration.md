# Extended Reality (XR) Integration

SAGE3 supports Extended Reality (XR) environments through native (stock) applications available 'out-of-the-box' as well as through a C# API for more advanced application development.

## SAGE3 using Built-In Applications
### Viewing SAGE3 in Meta Quest Browser
SAGE3 can be viewed and interacted with in virtual reality (VR) using the Meta Quest 2's built in web browser 'Meta Quest Browser.' This provides the same functionality that can be found using a standard web browser.

The Quest controllers can be used to navigate and interact with SAGE2 rooms and boards. Also supports Tracked Keyboard in the Quest 2 and Quest Pro to more easily enter text.

The multi-browser support in the Meta Quest Browsers allows more immersion by surrounding the user in up to three different SAGE3 boards at a time.

![SAGE3_MetaQuestBrowserWide](https://user-images.githubusercontent.com/4130026/224835970-92c8929d-1e4c-4018-acef-6dfdfec4afc8.png)


### Streaming VR to SAGE3

A standalone application to view SAGE3 assets and applications in VR. Currently works on Oculus Quest2 and displays a list of all the open applications and assets on the SAGE3 client it is configured for (Currently configured for dev server). Can view small models of interest in the application. Works for models up to 73 mB. The ability to render bigger models is still a work in progress. Uses VRTK v4 SDK in order to deploy the application from Unity to Quest2.  

![dnamolecule](https://user-images.githubusercontent.com/19904581/224168828-3b3a0a2d-2505-43f1-96d5-96bf52bceea3.jpg)
_Fig. 1: A DNA molecule rendered using the SAGE3 VR application in Quest2_

### SAGE3 Webview Testing with Quest2

We can directly stream our Quest2 content into SAGE3 web view using the steps below.

Steps:
1. Make sure the Quest2 device and computer are on the same network.
2. Open Webview in SAGE3 on the computer.
3. Navigate to oculus.com/casting in the Webview.
4. Login to your Oculus account (a shareable account).
5. Login with the same account on the Quest2 device (You may already be logged in if the device has been in use).
5. On your device navigate to the Camera icon and click on the Cast Button, select Computer, and start casting.
6. On your device open any application you wish to use.

The content will now be streamed into SAGE3. Anybody who can log in to the Oculus account with the same credentials within SAGE3 webview can now view the Quest2 content on their SAGE3 board.

![webviewcast](https://user-images.githubusercontent.com/19904581/224113203-d426338e-e737-4e30-bed5-da7ef81ed77d.png)
_Fig. 2: Casting a Quest2 App into SAGE3_

## Unity Applications with SAGE3 API Integration
A series of [example applications](https://github.com/SAGE-3/sageCSharpUnityAPI) are available using the wsSAGE C# API to connect to a SAGE3 server and both retrieve information about specific SAGE3 rooms, boards, assets, and running applications as well as sending information back to a SAGE3 server to interact with a board or specific applications.

The current list of example project:
### API Tester
A basic application to test general functionality of the C# API. Connects to a SAGE3 server and displays the current list of Rooms, Board, Assets, and Active Applications.

### glTF Model Viewer
An ongoing use case scenario to test bi-directional communication between the glTF 3D Model Viewer Application in SAGE3 and a Unity application (either as a standalone or VR application).

The example Unity project connects to a SAGE3 server, retrieves the list of available assets and active applications, and filters applications by type to display only glTF Viewers.

The glTF model is then downloaded from the SAGE3 server, parsed and loaded in real-time in Unity, then displayed as a 3D model. The camera view from SAGE3 is synced with the camera in Unity by using the 'subscribe' board feature of the wsSAGE API.

## wsSAGE C# API
C# API for communicating between Unity and SAGE3 servers. This API is a framework to simplify communication to a SAGE3 server by providing an object-based C# wrapper around the JSON websocket requests and responses. This API and example projects are available at [sageCSharpUnityAPI](https://github.com/SAGE-3/sageCSharpUnityAPI).

The example scene (Assets/Scenes/APITester.scene) and ([Assets/wsSAGE/SAGEAPIExampleTester.cs](https://github.com/SAGE-3/sageCSharpUnityAPI/blob/master/Assets/wsSAGE/SAGEAPIExampleTester.cs)) is a good place to get started. We will be deconstructing the API calls in SAGEAPIExampleTester.cs in following sections.

Websocket communication is implemented using NativeWebSocket (https://github.com/endel/NativeWebSocket) since it supports Headers which are required to authenticate with a SAGE3 server.

In the following examples, the more SAGE3 API calls will be shown in addition to the internal websocket information to help better illustrate how the API works.

### Connecting to a SAGE3 Server
Initial connection to a SAGE3 server is done using the wsSAGE3.cs script found in the [sageCSharpUnityAPI](https://github.com/SAGE-3/sageCSharpUnityAPI). The example APITester.scene will automatically connect to a localhost SAGE3 server using the following command:

```C#
sageAPI.ConnectToSAGE3("localhost:4200", false);
```

Where 'localhost:4200' is the IP address and port of the SAGE3 server. The second parameter is a bool which specifies if the target server using a secure (wss) or non-secure (ws) websocket connection. The main live SAGE3 servers are using a secure wss connection while localhost development servers typically use non-secure ws websockets.

In addition to specifying the address and secure flag, you will also need to have a valid API token which is read from 'Assets/Keys/token.json'

This API call resolves to a websocket connection request with looks like:

```C#
// Authorization Header read as a JSON string
Dictionary<string, string> headers = new Dictionary<string, string>();
headers.Add("Authorization", "Bearer " + token);

client = new WebSocket("ws://localhost:4200/api", headers);
```

With the 'token' read from token.json which looks like:

```JSON
{
    "token": "sampletokentext_abcdefg123456789"
}
```

Once you have a successful connection to a SAGE3 server, you can begin getting information from the server using GET requests.

### GET Rooms
One of the first GET requests you'll probably want to do after connecting to a SAGE3 server is get the Room information since this can be useful to reference the Room ID in later requests.

In the SAGE3 C# API, all GET requests require a callback function that will be called when the response to the GET request is received.

```C#
// Callbacks from SAGEAPI
Action<object> getRoomsCallback;

void Start()
{
    sageAPI = GetComponent<wsSAGE3>();

    // Assign callbacks to a function
    getRoomsCallback += GetRoomsCallback;

    // Send the GET request
    sageAPI.GetRooms(getRoomsCallback);
}

void GetRoomsCallback(object callbackData)
{
    RoomQuery roomQuery = (RoomQuery)callbackData;

    // Iterate through room list
    foreach(Room room in roomQuery.data)
    {
        // Print out the name of the room
        Debug.Log(room.data.name);
    }
}
```

When wsSAGE.GetRooms() is called, it sends a websocket GET request to the SAGE3 server in JSON format:

```JSON
{
    "route": "/api/rooms/",
    "method": "GET",
    "id": "fd739d22-0763-477e-abfe-6b0b5503d1aa"
}
```

Where "id" is an auto generated GUID string which identifies this GET request. This ID is used to match the GET response with the callback function.

Once the GET Rooms response is received, wsSAGE will parse the JSON file into a C# object 'RoomQuery' which is an object representation of the original JSON response. The full list of C# Serializable class objects derived from the JSON responses can be found in ([Assets/wsSAGE/SAGEJsonHelper.cs](https://github.com/SAGE-3/sageCSharpUnityAPI/blob/master/Assets/wsSAGE/SAGEJsonHelper.cs)).

Example JSON Response to GET Rooms:
```JSON
{
"data":
    [
        {
        "_createdAt": 1663722087929,
        "_createdBy": "-",
        "_id": "0fffd2cd-9158-4fa5-9d28-4f929cc2367f",
        "_updatedAt": 1663722087929,
        "_updatedBy": "-",
        "data":
            {
            "color": "green",
            "description": "Builtin default room",
            "isListed": true,
            "isPrivate": false,
            "name": "Main Room",
            "ownerId": "-",
            "privatePin": ""
            }
        }
    ],
"id": "fd739d22-0763-477e-abfe-6b0b5503d1aa",
"success": true
}
```

Example of using the wsSAGE C# API to access RoomQuery data (compared to original JSON):

```C#
RoomQuery roomQuery = (RoomQuery)callbackData;

// Iterate through room list
foreach(Room room in roomQuery.data)
{
    long _createdAt = room._createdAt;
    string _createdBy = room._createdBy;
    string _id = room._id;
    string _updatedBy = room._updatedBy;

    string color = room.data.color;
    string description = room.data.description;
    bool isListed = room.data.isListed;
    bool isPrivate = room.data.isPrivate;
    string name = room.data.name;
    string ownerId = room.data.ownerId;
    string privatePin = room.data.privatePin;
}
```

### GET Boards
Very similar to how GET Rooms above works.

In the SAGE3 C# API, all GET requests require a callback function that will be called when the response to the GET request is received.

```C#
// Callbacks from SAGEAPI
Action<object> getBoardsCallback;

void Start()
{
    sageAPI = GetComponent<wsSAGE3>();

    // Assign callbacks to a function
    getRoomsCallback += GetBoardsCallback;

    // Send the GET request
    sageAPI.GetBoards(getBoardsCallback);
}

void GetBoardsCallback(object callbackData)
{
    BoardQuery boardQuery = (BoardQuery)callbackData;

    // Iterate through board list
    foreach(Board board in boardQuery.data)
    {

    }
}
```

When wsSAGE.GetBoards() is called, it sends a websocket GET request to the SAGE3 server in JSON format:

```JSON
{
    "route": "/api/boards/",
    "method": "GET",
    "id": "8fa971db-d96e-43a9-ac35-250917954428"
}
```

Where "id" is an auto generated GUID string which identifies this GET request. This ID is used to match the GET response with the callback function.

Once the GET Boards response is received, wsSAGE will parse the JSON file into a C# object 'BoardQuery' which is an object representation of the original JSON response. The full list of C# Serializable class objects derived from the JSON responses can be found in ([Assets/wsSAGE/SAGEJsonHelper.cs](https://github.com/SAGE-3/sageCSharpUnityAPI/blob/master/Assets/wsSAGE/SAGEJsonHelper.cs)).

Example JSON Response to GET Boards:
```JSON
{
"data":
    [
        {
        "_createdAt": 1663722087932,
        "_createdBy": "-",
        "_id": "863c9963-5d7b-4823-8e3b-97a8d28efb1d",
        "_updatedAt": 1674190753657,
        "_updatedBy": "5b54824d-f260-46e6-b826-0c04101ab6b1",
        "data":
            {
            "color": "green",
            "description": "Builtin default board",
            "isPrivate": false,
            "name": "Main Board",
            "ownerId": "-",
            "privatePin": "",
            "roomId": "0fffd2cd-9158-4fa5-9d28-4f929cc2367f",
            "whiteboardLines":
                [
                    {
                    "id": "1668717021049",
                    "isComplete": true,
                    "points":
                        [
                        1504637.22369295,
                        1505441.5915868,
                        1504629.98847042,
                        1505438.93645927
                        ],
                    "userColor": "red",
                    "userId": "5b54824d-f260-46e6-b826-0c04101ab6b1"
                    }
                ]
            }
        }
    ],
"id": "8fa971db-d96e-43a9-ac35-250917954428",
"success": true
}
```

### GET Assets

### GET Apps

### SUB Boards