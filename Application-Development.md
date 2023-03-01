## Getting Started

Applications within SAGE3 are similar to an Application on an Operating System. Within SAGE3 Applications exist on `Boards` and can be manipulated by various clients. There are two types of Applications: Plugin Applications and Integrated Applications. 

- **Plugin Applications:** Developed outside of the SAGE3 source code and are uploaded to a SAGE3 server.
- **Integrated Applications:** Developed within the SAGE3 source code.

Plugin Applications allow developers to develop their application however they want. It can be a Vanilla HTML/JS webpage, React App, Angular, Svelt, Vue...any framework is supported. Developers can also use any library they desire without the worry of cross pollution without Applications. With the `@sage3/sageplugin` (optional) you can also sync your applications state across clients.

Integrated Applications are developed within the SAGE3 source code and are built/integrated into the bundled SAGE3 Webapp. Integrated applications have more access to SAGE3 features but are also more restricted. 

Currently the best way to develop a new app for SAGE3 is to use the [@sage3/sageplugin](https://www.npmjs.com/package/@sage3/sageplugin) npm package. This way you don't have to work with the SAGE3 source code and can develop your app in which ever environment of your choosing, we recommend [Vite](https://vitejs.dev). You can also ignore using the @sage3/sageplugin package completely and just develop a vanilla webapp or webpage. 

## Plugin Application

**IMPORTANT!!**

The one key thing to ensure are imports in your distributed `index.html` (assets, scripts, styles, etc.) are referenced with relative paths.
- Instead of `<script src="script.js">`
- It has to be relative, `<script src="./script.js"/>`

The Vite example here configures this in step 3, with the `vite.config.js` file, so you don't have to worry about it. If you use your own framework you will have to ensure the paths are relative.

### Webapp

You do not have to use the @sage3/sageplugin library, but without it you will not be able to sync state across clients. Using the @sage3/sageplugin library enables developers to leverage SAGE3 to sync state for their Plugin App across clients.

To get started you can make your application using which ever framework you desire but we recommend [ViteJs](https://vitejs.dev) 

Ensure you have NodeJs installed and create a new project with Vite.



1. Create a new project for you plugin app. I'm using Vanilla (No framework) and Typescript, but you don't have to.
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
3. Configure Vite by updating or creating a file in the root folder of the project named `vite.config.js`, or `vite.config.ts` for Typescript, and copy the text below into it. If the file already exists just update the config object with `base` and `outDir` property. This step ensures that when you go to build your plugin app the `index.html` file will have relative paths to the various references.
```
import { defineConfig } from "vite";

export default defineConfig({
  base: "./",
  build: {
    outDir: `./dist/sage3_plugin_app`,
  },
});
```
4. Create you app within the src folder. Vite comes with some boiler plate code to get you started.
5. (OPTIONAL) Install the [@sage3/sageplugin](https://www.npmjs.com/package/@sage3/sageplugin) library.
```
npm install @sage3/sageplugin
```
6. (OPTIONAL) Utilize the @sage3/sageplugin library. Here is a basic example:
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
8. If successful, there should be a folder named `sage3_plugin_app` in the `dist` folder. It should have an `index.html` file.
```
/dist
  /sage3_plugin_app
    /index.html
    /...other files/folders related to your plugin app
```
9. Zip the `sage3_plugin_app` folder using your Operating System's tools.
10. Skip to the `Upload` Section.



### Unity

You can also upload a Unity WebGL application through the SAGE3 Plugin Interface. We currently don't have a way to sync state across clients but it is a way to share your Unity Applications through SAGE3.

1. Set you Build Target to WebGL.

<img src="https://user-images.githubusercontent.com/19752298/220777612-f99b5666-722d-46d5-a5b5-bc6981124b43.png" height="400px"/>

2. Disable the Compression Format. Under Player Settings > Publish Settings > Compression Format > `Disabled`

<img src="https://user-images.githubusercontent.com/19752298/220778228-ca569df6-dc5c-481b-b648-9de8d7587819.png" height="400px"/>

3. Build your Unity Project.

4. Zip you Unity Project's Build folder from step 3.

5. Skip to the Upload Section.
 
### Upload to a SAGE3 Server

1. Open SAGE3 and go to the server of your choice.
2. Open the Plugin Menu from the lower left corner Main menu.

<img src="https://user-images.githubusercontent.com/19752298/220774198-4f0001cb-1fc2-4284-9818-d7dc1ec34285.png" height="300px"/>

3. Under `Upload` select the `zip` file created above. Enter you Plugin's name, and your Plugin's Description. Click `Upload`.

<img src="https://user-images.githubusercontent.com/19752298/220774658-985f493b-d82a-41f2-9cf9-b2f479e596b5.png" height="400px"/>

4. After your plugin uploads it should appear in the `Your Plugins` list.

<img src="https://user-images.githubusercontent.com/19752298/220774833-47f050fb-0aaf-4088-8621-9e6b69625eb3.png" height="400px"/>

5. Navigate to a board of your choosing.

6. Within the Plugin Panel you should now see your newly uploaded Plugin.

<img src="https://user-images.githubusercontent.com/19752298/220775097-ebdde9bc-846b-4dd1-bd1c-a096ba158e39.png" height="400px"/>

7. Click your Plugin's button from the Plugin Panel to open it on the board.

<img src="https://user-images.githubusercontent.com/19752298/220775466-283b7e4d-4592-4c17-9ba4-25b3493b14c8.png" height="400px"/>

## Integrated Application

An Integrated Application is a SAGE3 App that is contained within the SAGE3 Source code. It is fully integrated within SAGE3 and has access to a lot more features than a Plugin Application. Documentation explaining how to develop an Integrated Application is **COMING SOON**.



