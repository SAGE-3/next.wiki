## Getting Started

Applications within SAGE3 are similar to an Application on an Operating System. Within SAGE3 Applications exist on `Boards` and can be manipulated by various clients. There are two types of Applications: Plugin Applications and Integrated Applications. 

- **Plugin Applications:** Developed outside of the SAGE3 source code and are uploaded to a SAGE3 server.
- **Integrated Applications:** Developed within the SAGE3 source code.

Plugin Applications allow developers to develop their application however they want. It can be a Vanilla HTML/JS webpage, React App, Angular, Svelt, Vue...any framework is supported. Developers can also use any library they desire without the worry of cross pollution without Applications. With the `@sage3/sageplugin` (optional) you can also sync your applications state across clients.

Integrated Applications are developed within the SAGE3 source code and are built/integrated into the bundled SAGE3 Webapp. Integrated applications have more access to SAGE3 features but are also more restricted. 

Currently the best way to develop a new app for SAGE3 is to use the [@sage3/sageplugin](https://www.npmjs.com/package/@sage3/sageplugin) npm package. This way you don't have to work with the SAGE3 source code and can develop your app in which ever environment of your choosing, we recommend [Vite](https://vitejs.dev). You can also ignore using the @sage3/sageplugin package completely and just develop a vanilla webapp or webpage. 

## Plugin Application

### Vanilla 

### Vite

### Unity

### Others

## Integrated Application

An Integrated Application is a SAGE3 App that is contained within the SAGE3 Source code. It is fully integrated within SAGE3 and has access to a lot more features than a Plugin Application. Documentation explaining how to develop an Integrated Application is COMING SOON.
COMING SOON


