File format to store the content of a board, including asset definitions and application states. 

Base of the schema for the collection:
```ts
export const SBSchema = z.object({
  _id: z.string(),
  _createdAt: z.number(),
  _updatedAt: z.number(),
  _updatedBy: z.string(),
  _createdBy: z.string(),
});
```

The, a application instance schema is:
```ts
export type AppSchema = {
  title: string;
  roomId: string;
  boardId: string;
  position: Position;    // { x: z.number(), y: z.number(), z: z.number() }
  rotation: Rotation;    // { x: z.number(), y: z.number(), z: z.number() }
  size: Size;            // { width: z.number(), height: z.number(), depth: z.number() }
  type: AppName;         // string, set of all the application names
  state: AppState;       // Application specific schema
  raised: boolean;
  dragging: boolean;
  pinned: boolean;
};
```

The application collection stores a union of `SBSchema` and `AppSchema`:
```ts
export type App = SBDoc & { data: AppSchema };
```

Each application defines its own `AppState`. For instance, the `Stickie` application schema is:
```ts
export const schema = z.object({
  text: z.string(),
  fontSize: z.number(),
  color: z.string(),
  lock: z.boolean(),
  executeInfo: z.object({
    executeFunc: z.string(),
    params: z.any(),
  }),
});
```