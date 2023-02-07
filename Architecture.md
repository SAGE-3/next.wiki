# Overall

## Simplified View
SAGE3 utilizes [NodeJs](https://nodejs.dev/en/) as the server-side platform, [React](https://reactjs.org) as a single page application frontend, and [Redis](https://redis.io) as the real time in-memory database. Redis is known for its performance and scalability, making it an ideal choice for realtime applications like SAGE3. NodeJs is used to serve the React web application and provide a simple and intuitive API to access the database through an interface called SAGEBase. SAGEBase utilizes REDIS as a non-relational database and stores data as JSON-like documents in collections. These design choices provide a flexible and scalable solution for managing data, with fast and efficient access to data stored in the database. 

<img src="https://user-images.githubusercontent.com/19752298/217091923-2c915569-c375-4650-9014-91862ff0fe1f.png" alt="arch-simple"  height="300">


![arch-simple](https://user-images.githubusercontent.com/5595452/217344519-45b4967f-f1c3-4124-b0e8-2232c4e8e0ed.png title="Architecture" caption="Caption of the pic")

## Detailed View

Within the SAGE3 architecture we have 3 core components. 

- **Homebase**
  - NodeJs server that manages the communication between the server and clients.
    - <u>HTTP/Websocket</u> : Serves the Webapp to clients, provides API endpoints using Express.js, and a websocket channel for data subscriptions.
    - <u>SAGEBase</u> : Redis database interface layer that manages SAGE3's state and provides a simplified API for storing JSON documents in collections within Redis. Handles authentication through OAuth providers using [Passport](https://www.passportjs.org).
    - <u>Asset Manager</u> : Handles file processing for various types and provides a file upload endpoint for the SAGE3 server. 

- **Webapp**
  - React Web Application
    - <u>HTTP/Websocket</u> : Communication between the client and the server. Handles sending CRUD operations to the JSON documents stored on the server. Manages subscriptions to collections or documents on the server using web sockets.
    - <u>Stores</u> : [Zustand](https://github.com/pmndrs/zustand) stores that manage the state of SAGE3 throughout the React application.  These are singleton stores that all the various React components interface with.
    - <u>Components</u> : React functional components that structure the SAGE3 GUI. Components only communicate with the Zustand stores or various React hooks to interact with SAGE3's state.

- **Foresight**
  - Python AI Functionality 

<img src="https://user-images.githubusercontent.com/19752298/217131814-a521d54f-78d5-4301-a82f-98b5065f5e6c.png" alt="arch-detailed"  height="550">






# Backend

## Homebase

### Node

### SAGEBase

### API/Routes

### Asset Manager

## Redis

## Foresight

## JupterLab

# Frontend

## Electron

## Webapp

### HTTP/WS

### Stores

### Components

# Cloud Services

## AI

## OAuth

## Twilio
