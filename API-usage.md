# SAGE3 API Usage

## Introduction

- Before you start, make sure you have the SAGE3 backend running. See [Integrated Application](Application-Development.md#integrated-application) for more information.
- Use the application generator to create a new application. See [Web development](Application-Development.md#web-development) to scaffold a new application with the associated data schema and various source files.
- The SAGE3 API is a REST/WS API that is used to communicate with the backend. However, most of the functionlity is abstracted away data stores, containing data and functions to operate on specific collections (user, board, rooms, applications, etc).

## Application State

We use the [`zod`](https://github.com/colinhacks/zod) library to define the schema of an application, inside the `index.ts` file. The `zod` library is a TypeScript library that allows us to define a schema for an object, and then use the `z.infer` function to infer the Typescript type of the object. This datatype is store as the `state` type, and is used throughout the application. The use of the `zod` library is not mandatory, but it is recommended to use it to ensure that we can export the application state as a schema that can be used by other languages (python, c#, etc). Zod can describe most data types, including arrays, objects, tuples, unions, intersections, and more.

In the same file, we define the default values for the state object, which is useful for initializing the state of the application. The name of the application is also exported, and is used to identify the application instances.

The four values (schema, state, init and name) are mandatory and must be exported. The application generator updates the SAGE3 internal structures to include your application. The list of applications is stored in the `apps.json` file, and the application values are added to the files `apps.ts`, `types.ts`, and `initialValues.ts`.

Here is an example of the `index.ts` file, for an application called `Counter` with a state variable `count` defined as a number with an initial value of 42:

```
import { z } from 'zod';

export const schema = z.object({
  count: z.number(),
});
export type state = z.infer<typeof schema>;

export const init: Partial<state> = {
  count: 42,
};

export const name = 'Counter';
```

An application schema consists of the state of the application as you defined it, and several other values that are used by the SAGE3 backend to identify the application, and to position it on the board. The schema is defined as follows:

```
export type AppSchema = {
  title: string;
  roomId: string;
  boardId: string;
  position: Position;
  size: Size;
  rotation: Rotation;
  type: AppName;
  state: AppState; // your application state
  raised: boolean;
};
```

Position, Rotation and Size are defined by SAGE3 internally:

```
export const PositionSchema = z.object({ x: z.number(), y: z.number(), z: z.number() });
export const RotationSchema = z.object({ x: z.number(), y: z.number(), z: z.number() });
export const SizeSchema = z.object({ width: z.number(), height: z.number(), depth: z.number() });
```

Each application instance is added the SAGEBase `application` collection. Every element in a SAGEBase collection also contains the following fields, added and managed by SAGE3:

```
export const SBSchema = z.object({
  _id: z.string(),
  _createdAt: z.number(),
  _updatedAt: z.number(),
  _updatedBy: z.string(),
  _createdBy: z.string(),
});
```

As a developer, you can read the values of the `_id`, `_createdAt`, `_updatedAt`, `_updatedBy` and `_createdBy` fields, but you should not modify them. The `_id` field is used to identify the application instance, and is used by the SAGE3 backend to identify the application instance. The `_createdAt`, `_updatedAt`, `_updatedBy` and `_createdBy` fields are used to track the history of the application instance, and are used by the SAGE3 backend to track the history of the application instance.

### Definition

### Update

### React

## Data Stores

### Application Store

### Board Store

### Other Stores
