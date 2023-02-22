## Getting Started

Applications within SAGE3 are similar to an Application on an Operating System. Within SAGE3 Applications exist on `Boards` and can be manipulated by various clients. There are two types of Applications: Plugin Applications and Integrated Applications. 

- **Plugin Applications:** Developed outside of the SAGE3 source code and are uploaded to a SAGE3 server.
- **Integrated Applications:** Developed within the SAGE3 source code.

Plugin Applications allow developers to develop their application however they want. It can be a Vanilla HTML/JS webpage, React App, Angular, Svelt, Vue...any framework is supported. Developers can also use any library they desire without the worry of cross pollution without Applications. With the `@sage3/sageplugin` (optional) you can also sync your applications state across clients.

Integrated Applications are developed within the SAGE3 source code and are built/integrated into the bundled SAGE3 Webapp. Integrated applications have more access to SAGE3 features but are also more restricted. 

Currently the best way to develop a new app for SAGE3 is to use the [@sage3/sageplugin](https://www.npmjs.com/package/@sage3/sageplugin) npm package. This way you don't have to work with the SAGE3 source code and can develop your app in which ever environment of your choosing, we recommend [Vite](https://vitejs.dev). You can also ignore using the @sage3/sageplugin package completely and just develop a vanilla webapp or webpage. 

## Plugin Application

### Without Plugin

You do not have to use the @sage3/sageplugin library, but without it you will not be able to sync state across clients.

To get started you can make you application using which ever framework you desire but we recommend [ViteJs](https://vitejs.dev) 

Ensure you have NodeJs installed and create a new project with Vite.

1. Create a new project for you application. I'm using Vanilla (No framework) and Typescript, but you don't have to.
```
npm create vite@latest my-first-sage-app
> Vanilla 
> Typescript
```
2. Initial Setup
```
cd my-first-sage-app
npm install
```
3. Configure vite by creating a file in the root folder of the project named `vite.config.js` and copy the text below into it.
```
import { defineConfig } from "vite";

import * as packageconfig from "./package.json";

export default defineConfig({
  base: "./",
  build: {
    outDir: `./dist/${packageconfig.name}`,
  },
});
```
4. Create you app within the src folder. Vite comes with some boiler plate code to get you started.
5. Build you app for deployment
```
npm run build
```
6. If successful, there should be a folder named `my-first-sage-app` in the `dist` folder.
7. Zip this folder using your Operating Systems tools.
8. Open SAGE3 and go to the server of your choice.
9. Open the Plugin Menu from the lower left corner Main menu.

<img src="https://user-images.githubusercontent.com/19752298/220774198-4f0001cb-1fc2-4284-9818-d7dc1ec34285.png" height="300px"/>

10. Under `Upload` select the `zip` file created above. Enter you Plugin's name, and your Plugin's Description. Click `Upload`.

<img src="https://user-images.githubusercontent.com/19752298/220774658-985f493b-d82a-41f2-9cf9-b2f479e596b5.png" height="400px"/>

11. After your plugin uploads it should appear in the `Your Plugins` list.

<img src="https://user-images.githubusercontent.com/19752298/220774833-47f050fb-0aaf-4088-8621-9e6b69625eb3.png" height="400px"/>

12. Navigate to a board of your choosing.

13. Within the Plugin Panel you should now see your newly uploaded Plugin.

<img src="https://user-images.githubusercontent.com/19752298/220775097-ebdde9bc-846b-4dd1-bd1c-a096ba158e39.png" height="400px"/>

14. Click your Plugin's button from the Plugin Panel to open it up on the board.

<img src="https://user-images.githubusercontent.com/19752298/220775466-283b7e4d-4592-4c17-9ba4-25b3493b14c8.png" height="400px"/>

### With Plugin

Using the @sage3/sageplugin library enables developers to leverage SAGE3 to sync state for their Plugin Ap across clients.

To get started you can make you application using which ever framework you desire but we recommend [ViteJs](https://vitejs.dev) 

Ensure you have NodeJs installed and create a new project with Vite.

1. Create a new project for you application. I'm using Vanilla (No framework) and Typescript, but you don't have to.
```
npm create vite@latest my-first-sage-app
> Vanilla 
> Typescript
```
2. Initial Setup
```
cd my-first-sage-app
npm install
```
3. Configure vite by creating a file in the root folder of the project named `vite.config.js` and copy the text below into it.
```
import { defineConfig } from "vite";

import * as packageconfig from "./package.json";

export default defineConfig({
  base: "./",
  build: {
    outDir: `./dist/${packageconfig.name}`,
  },
});
```
4. Create you app within the src folder. Vite comes with some boiler plate code to get you started.
5. Install the [@sage3/sageplugin](https://www.npmjs.com/package/@sage3/sageplugin) library.
```
npm install @sage3/sageplugin
```
6. Utilize the @sage3/sageplugin library. Here is a basic example:
```
// Import the Package
import { SAGE3Plugin } from "@sage3/sageplugin";

// You Plugin app state type
type CounterState = {
  count: number;
}

// The local variable we a syncing for this example.
const counter = 0;

// Intialize the SAGE3Plugin.
// Only intalize once. Utilize it as a singleton throughout your app.
const s3api = new SAGE3Plugin<CounterState>();

// Subscribe to updates from the SAGE3 server when other clients update the state.
s3api.subscribeToUpdates((state) => {
  if (state.data.state.count) {
    counter = state.data.state.count;
  }
});

// Push an update to the SAGE3 server.
s3api.update({ state: { count: counter + 1 } });

// Can also reference the current state object from the S3Plugin
const currentCount = s3api.state.data.state.count;
s3api.update({ state: { count: currentCount + 1 } });
```

7. Build you app for deployment
```
npm run build
```
8. If successful, there should be a folder named `my-first-sage-app` in the `dist` folder.
9. Zip this folder using your Operating Systems tools.
10. Open SAGE3 and go to the server of your choice.
11. Open the Plugin Menu from the lower left corner Main menu.

<img src="https://user-images.githubusercontent.com/19752298/220774198-4f0001cb-1fc2-4284-9818-d7dc1ec34285.png" height="300px"/>

12. Under `Upload` select the `zip` file created above. Enter you Plugin's name, and your Plugin's Description. Click `Upload`.

<img src="https://user-images.githubusercontent.com/19752298/220774658-985f493b-d82a-41f2-9cf9-b2f479e596b5.png" height="400px"/>

13. After your plugin uploads it should appear in the `Your Plugins` list.

<img src="https://user-images.githubusercontent.com/19752298/220774833-47f050fb-0aaf-4088-8621-9e6b69625eb3.png" height="400px"/>

14. Navigate to a board of your choosing.

15. Within the Plugin Panel you should now see your newly uploaded Plugin.

<img src="https://user-images.githubusercontent.com/19752298/220775097-ebdde9bc-846b-4dd1-bd1c-a096ba158e39.png" height="400px"/>

16. Click your Plugin's button from the Plugin Panel to open it up on the board.

<img src="https://user-images.githubusercontent.com/19752298/220775466-283b7e4d-4592-4c17-9ba4-25b3493b14c8.png" height="400px"/>


### Vite

### Unity

### Others

## Integrated Application

An Integrated Application is a SAGE3 App that is contained within the SAGE3 Source code. It is fully integrated within SAGE3 and has access to a lot more features than a Plugin Application. Documentation explaining how to develop an Integrated Application is **COMING SOON**.



