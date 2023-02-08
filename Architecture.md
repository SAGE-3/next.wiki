# Overall

## Overview
SAGE3 utilizes [NodeJs](https://nodejs.dev/en/) as the server-side platform, [React](https://reactjs.org) as a single page application frontend, and [Redis](https://redis.io) as the real time in-memory database. Redis is known for its performance and scalability, making it an ideal choice for realtime applications like SAGE3. NodeJs is used to serve the React web application and provide a simple and intuitive API to access the database through an interface called SAGEBase. SAGEBase utilizes REDIS as a non-relational database and stores data as JSON-like documents in collections. These design choices provide a flexible and scalable solution for managing data, with fast and efficient access to data stored in the database. 

Within the SAGE3 codebase we have 3 core components. 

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

<img src="https://user-images.githubusercontent.com/19752298/217131814-a521d54f-78d5-4301-a82f-98b5065f5e6c.png" alt="arch-detailed"  height="550" />


# Backend

## Homebase

Homebase is the backend server of SAGE3 and serves as a communication bridge between the clients and the database. It also handles asset uploads and serves the React-based Webapp. 

### Node

Homebase is built using NodeJs and Express, and is written in Typescript. 

### SAGEBase

SAGEBase is a database interface for Redis developed for SAGE3. It leverages Redis to create a fast a NoSQL document-oriented database. SAGEbase allows developers to create Collections and store Documents within them. Documents within SAGEBase are JSON objects. Documents and Collections support CRUD style operations and also support subscriptions for Document EVENTS: 'CREATE', 'UPDATE', 'DELETE'. 

A Car Collection example:
```
// Create a SAGEBase configuration
const sbConfig: SAGEBaseConfig = {
    projectName: 'Automobiles', // Name of the project. Can use the same Redis database for multiple SAGEBase projects.
    redisUrl: 'redis://localhost:6379', // URL of the Redis server.
  };

// Initialize SAGEBase
await SAGEBase.init(sbConfig);

// Create a Car type. This defines the Car Document schema.
type Car = {
  make: string;
  model: string;
  year: number;
};

// Create a Car Collection using SAGEBase.
// 'cars' is the name of the collection.
// The second parameter are the fields to index so they are queryable. So this collection only indexes 'model' and 'year'
const carCollection = await SAGEBase.Database.collection<Car>('cars', { model: '', year: 0 });

// Subscribe to Document EVENTS ('CREATE', 'UPDATE', 'DELETE') on the Car Collection.
carCollection.subscribe((message) => {
  // This would be called after the code below runs.
  // 1. First Event message would be CREATE and contain the new Document state.
  // 2. Second Event message would be UPDATE and contain the updated Document state.
  // 3. Third Event message would be DELETE
})

// CREATE a new Car Document in the Collection. This returns a REF to the Document in the database.
const wrxRef = await carCollection.addDoc({ make: 'Subaru', model: 'WRX', year: 2019 }, '');

// Read the Document from the database.
const wrxDoc = await wrxRef.read();

// UPDATE the Document
await wrxRef.update({year: 2020});

// DELETE the Document
await wrxRef.delete();
```

Collections and Documents are organized within Redis using the standard Redis prefix naming conventions. For the previous example the WRX Car would be stored with this Redis key:

```
//PROJECT_NAME:MODULE:COLLECTION_NAME:DOC_UID
AutoTown:DB:cars:ec3dcbe8-8e0f-4fa8-89e1-b8c9663eae64
```

Module refers to the SAGEBase module, in this case the Database `DB` module. Each Document is created with a unique UID automatically using the [UUID](https://www.npmjs.com/package/uuid) package. 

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
