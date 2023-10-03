# Server Deployment

The SAGE3 server can be deployed on a Window, Mac or Linux machine with a fully qualified name and a SSL certificate to support HTTPS.

## Requirements

- Windows, MacOS, or Linux operating system
- Docker installation
- Fully Qualified Domain Name (FQDN)
  - i.e. A hostname recognized on a public network or your institutions private network
    - Ex. myserver.mycompany.com
    - Ex. myserver.cs.university.edu
- SSL Certificates for server (or wildcard certificate for a domain)
- Optional services:
  - Google OAuth credentials, for authentication
  - CILogin OAuth credentials, for authentication
  - Apple with 'Sign in with Apple' credentials, for authentication
  - Twilio API registration, for screen sharing

## Installation

### Windows

1. Install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)

2. Install Windows Subsystem for Linux WSL using distribution Ubuntu 22.04

3. (optional) You can install Visual Studio Code with the WSL extension to edit some files inside WSL.

```
# Open Powershell
wsl --install -d Ubuntu-22.04
```

3. Install Node.js within the WSL subsystem

```
# Open Powershell and switch to WSL
wsl

# Ensure Curl is installed
sudo apt-get install curl

# Install Node.js repository
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
# Install Node.js
sudo apt-get install -y nodejs
# Test
node -v
```

4. Download the [SAGE3 Linux AMD64 Server Package](https://github.com/SAGE-3/next/releases/download/server-1.1/SAGE3-1.1-linux-amd64.tgz) and extract it within the WSL subsystem

```
# Open Powershell and switch to WSL
wsl

# Download the file if not done already
curl -LJO https://github.com/SAGE-3/next/releases/download/server-1.1/SAGE3-1.1-linux-amd64.tgz

# Move the downloaded file to your user's home folder
mv SAGE3-1.1-linux-amd64.tgz ~
cd ~

# Extract file
tar xvfz SAGE3-1.1-linux-amd64.tgz
cd SAGE3-1.1
```

5. Copy your SSL Certificates to the configurations folder. There should be two files, your PRIVATE key and the CERTIFICATE file

```
# Open Powershell and switch to WSL
wsl

# Copy SSL Certs to the SAGE3 Keys folder. Remember these names for a later step.
cp PRIVATE_KEY_FILE ~/SAGE3-1.1/configurations/node/keys
cp CERTIFICATE_FILE ~/SAGE3-1.1/configurations/node/keys
```

6. Copy the SSL Files to the JupyterLab Folder

```
# Open Powershell and switch to WSL
wsl

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Copy SSL Files
cp ./configurations/node/keys/PRIVATE_KEY_FILE ./configurations/jupyter/conf/keys/private-key.key
cp ./configurations/node/keys/CERTIFICATE_FILE ./configurations/jupyter/conf/keys/certificate.crt
```

7. Generate JWT Keys and Token

```
# Open Powershell and switch to WSL
wsl

# Switch to the SAGE3 Node Keys Directory
cd ~/SAGE3-1.1/configurations/node/keys

# Generate JWT Keys and Token
./genJWT_keys.sh
./genJWT_token.sh
```

8. Edit the `.env` File

```
# Open Powershell and switch to WSL
wsl

# Change directory to the SAGE3 Server Folder
cd ~/SAGE3-1.1

# Edit .env file with your preferred editor
vim .env
SAGE3_SERVER=YOUR_SERVERS_HOST_NAME
FUNCX_SDK_CLIENT_ID= # This can be ignored for now
FUNCX_SDK_CLIENT_SECRET= # This can be ignored for now
TOKEN= # token value copied without “” from: configurations/node/keys/token.json
```

9. Edit the Configuration file `sage3-prod.hjson`

```
# Open Powershell and switch to WSL
wsl

# Change directory to the SAGE3 Server Node Folder
cd ~/SAGE3-1.1/configurations

# Edit the sage3-prod.hjson file with your preferred editor
# The file is documented with instructions.
vim sage3-prod.hjson
```

10. Start Docker Desktop within Windows

11. Pull the Docker Images

```
# Open Powershell and switch to WSL
wsl

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Pull images
docker compose pull

# Might take a while but results should be:
Pulling redis-server ... done
Pulling node-server  ... done
Pulling python       ... done
Pulling jupyter      ... done
```

12. Start the Server

```
# Open Powershell and switch to WSL
wsl

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Start Server
./GO

# To Stop the Server
./STOP
```

### MacOS

1. Install [Docker Desktop for macOS](https://www.docker.com/products/docker-desktop/)

- Make sure to select the architecture (M1 or Intel) that matches your machine

2. Install NodeJS 18.xx

- Navigate to [NodeJS Downloads](https://nodejs.org/en/download/) and download the latest v18.x of NodeJS for your machine

3. Download a SAGE3 server package:

- [SAGE3 Linux AMD64 Server Package for Intel CPUs](https://github.com/SAGE-3/next/releases/download/server-1.1/SAGE3-1.1-linux-amd64.tgz) and extract it
- [SAGE3 macOS ARM64 Server Package for Arm CPUs](https://github.com/SAGE-3/next/releases/download/server-1.1/SAGE3-1.1-macos-arm64.tgz) and extract it

```
# Open a Terminal

# Move the downloaded file to your user's home folder
mv SAGE3-1.1-linux-arm64.tgz ~
cd ~

# Extract file
tar xvfz SAGE3-1.1-linux-arm64.tgz
cd SAGE3-1.1
```

4. Copy your SSL Certificates to the configurations folder. There should be two files, your PRIVATE key and the CERTIFICATE file

```
# Open a Terminal

# Copy SSL Certs to the SAGE3 Keys folder. Remember these names for a later step.
cp PRIVATE_KEY_FILE ~/SAGE3-1.1/configurations/node/keys
cp CERTIFICATE_FILE ~/SAGE3-1.1/configurations/node/keys
```

5. Copy the SSL Files to the JupyterLab Folder

```
# Open a Terminal

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Copy SSL Files
cp ./configurations/node/keys/PRIVATE_KEY_FILE ./configurations/jupyter/conf/keys/private-key.key
cp ./configurations/node/keys/CERTIFICATE_FILE ./configurations/jupyter/conf/keys/certificate.crt
```

6. Generate JWT Keys and Token

```
# Open a Terminal

# Switch to the SAGE3 Node Keys Directory
cd ~/SAGE3-1.1/configurations/node/keys

# Generate JWT Keys and Token
./genJWT_keys.sh
./genJWT_token.sh
```

7. Edit the `.env` File

```
# Open a Terminal

# Change directory to the SAGE3 Server Folder
cd ~/SAGE3-1.1

# Edit .env file with your preferred editor
vim .env
SAGE3_SERVER=YOUR_SERVERS_HOST_NAME
FUNCX_SDK_CLIENT_ID= # This can be ignored for now
FUNCX_SDK_CLIENT_SECRET= # This can be ignored for now
TOKEN= # token value copied without “” from: configurations/node/keys/token.json
```

8. Edit the Configuration file `sage3-prod.hjson`

```
# Open a Terminal

# Change directory to the SAGE3 Server Node Folder
cd ~/SAGE3-1.1/configurations

# Edit the sage3-prod.hjson file with your preferred editor
# The file is documented with instructions.
vim sage3-prod.hjson
```

9. Start Docker Desktop for macOS

10. Pull the Docker Images

```
# Open a Terminal

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Pull images
docker compose pull

# Might take a while but results should be:
Pulling redis-server ... done
Pulling node-server  ... done
Pulling python       ... done
Pulling jupyter      ... done
```

11. Start the Server

```
# Open a Terminal

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Start Server
./GO

# To Stop the Server
./STOP
```

### Ubuntu

1. Install Docker for ubuntu

- Do not install `Docker Desktop` for Ubuntu. Instead, install `Docker Engine` for Ubuntu
- Have a `sudo` capable user account (not root)

```
# Open a Terminal

# Install docker
sudo apt-get install docker.io docker-compose-plugin

# Add the user to the docker group
sudo usermod -aG docker [username]

# Create the new group
newgrp docker

# Close terminal and open a new one
```

- Test docker installation

```
# Open a Terminal

# Check docker status
docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

# Run the test container hello-world
docker run --rm hello-world

# It pulls hello-world image
# It runs the image
# It deletes the container after it is done
```

2. Install NodeJS 18.xx

- Installation using NodeSource repository

```
# Open a Terminal

curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

- Test NodeJS installation

```
# Open a Terminal
node -v
```

3. Download a SAGE3 server package:

- [SAGE3 Linux AMD64 Server Package for Intel CPUs](https://github.com/SAGE-3/next/releases/download/server-1.1/SAGE3-1.1-linux-amd64.tgz) and extract it

```
# Open a Terminal

# Move the downloaded file to your user's home folder
mv SAGE3-1.1-linux-arm64.tgz ~
cd ~

# Extract file
tar xvfz SAGE3-1.1-linux-arm64.tgz
cd SAGE3-1.1
```

4. Copy your SSL Certificates to the configurations folder. There should be two files, your PRIVATE key and the CERTIFICATE file

```
# Open a Terminal

# Copy SSL Certs to the SAGE3 Keys folder. Remember these names for a later step.
cp PRIVATE_KEY_FILE ~/SAGE3-1.1/configurations/node/keys
cp CERTIFICATE_FILE ~/SAGE3-1.1/configurations/node/keys
```

5. Copy the SSL Files to the JupyterLab Folder

```
# Open a Terminal

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Copy SSL Files
cp ./configurations/node/keys/PRIVATE_KEY_FILE ./configurations/jupyter/conf/keys/private-key.key
cp ./configurations/node/keys/CERTIFICATE_FILE ./configurations/jupyter/conf/keys/certificate.crt
```

6. Generate JWT Keys and Token

```
# Open a Terminal

# Switch to the SAGE3 Node Keys Directory
cd ~/SAGE3-1.1/configurations/node/keys

# Generate JWT Keys and Token
./genJWT_keys.sh
./genJWT_token.sh
```

7. Edit the `.env` File

```
# Open a Terminal

# Change directory to the SAGE3 Server Folder
cd ~/SAGE3-1.1

# Edit .env file with your preferred editor
vim .env
SAGE3_SERVER=YOUR_SERVERS_HOST_NAME
FUNCX_SDK_CLIENT_ID= # This can be ignored for now
FUNCX_SDK_CLIENT_SECRET= # This can be ignored for now
TOKEN= # token value copied without “” from: configurations/node/keys/token.json
```

8. Edit the Configuration file `sage3-prod.hjson`

```
# Open a Terminal

# Change directory to the SAGE3 Server Node Folder
cd ~/SAGE3-1.1/configurations

# Edit the sage3-prod.hjson file with your preferred editor
# The file is documented with instructions.
vim sage3-prod.hjson
```

9. Pull the Docker Images

```
# Open a Terminal

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Pull images
docker compose pull

# Might take a while but results should be:
Pulling redis-server ... done
Pulling node-server  ... done
Pulling python       ... done
Pulling jupyter      ... done
```

10. Start the Server

```
# Open a Terminal

# Change to the SAGE3 Server Directory
cd ~/SAGE3-1.1

# Start Server
./GO

# To Stop the Server
./STOP
```

## Configuration

The server configuration file is located here: `/configurations/node/sage3-prod.hjson`.

This is JSON file that support comments and slightly more relaxed syntax.
Make sure to stop the server (./STOP) before editing the file, and restart the server afterwards (./GO)

This file allows you to configure your server to your specific needs.

```
{
   // Is the server in production mode.
   // Leave as true if you are deploying your server.
  "production": true,

   // Name of the server to show in the UI
  "serverName": "My Local Server",

  // HTTP Settings
  "port": 443,
  "tlsVersion": "TLSv1.2",

  // SSL Certificate names
  "ssl": {
    // Located in the `/configurations/node/keys' folder
    "certificateFile": "localhost-server.crt",
    "certificateKeyFile": "localhost-server.key"
  },

  // These can be left alone, they are used to find the assets
  "root": ".",
  "public": "dist/apps/homebase/assets",
  "assets": "dist/apps/webapp/assets/",

  // Redis Database Config
  "redis": {
    // The Redis Database URL.
    // If using the default deployment, leave as such.
    "url": "redis://redis-server:6379"
  },

  // Fluentd log configuration
  "fluentd": {
    "server": "fluentd-server",
    "port": 24224,
    "databaseLevel": "partial" // all | partial | none
  },

  // Fastapi python server
  "fastapi": {
    "url": "http://fastapi:8000"
  },

 // External Services
 "services": {
    // To enable screen sharing you must register for a Twilio account.
    // Video Rooms is the Twilio feature we use for ScreenSharing.
    // After setting this, ensure 'Screenshare' is in the 'features.apps` array.
    twilio: {
      // Your Account SID from www.twilio.com/console
      accountSid: "",
      // API Key.
      apiKey: "",
      // API Secret
      apiSecret: ""
    },
    "openai": {
      // API Key
      "apiKey": "",
      // Model name: gpt-3.5-turbo, gpt-4, davinci, ...
      "model": "gpt-3.5-turbo"
    }
  },

  // How to enable/disable some features for safety
  "features": {
    // Enable Plugins. Allows uploading of Webapps.
    plugins: true,
    // Which Apps to enable.  Available Apps:
    // ChartMaker, JupyterLab, Notepad, SageCell, Stickie, Screenshare, Webview
    apps: ["Chat", "MapGL", "Notepad", "SageCell", "Stickie", "Screenshare", "Webview"],
  },

  // Auth Configuration
  "auth": {
    // Secret HASH for the sessions. Change this to something unique.
    "sessionSecret": "SUPERSECRET!!$$",
    // Max age for a session per user. In milliseconds. 7 days
    "sessionMaxAge": 604800000,
    // Which login strategies to enable for the server.
    // If you enbable them ensure you add the relevant config information below.
    "strategies": [
      "google",
      "apple",
      "cilogon",
      "guest",
      "jwt"
    ],
    // A List of emails to enable those users to be admins.
    // This will enable a ADMIN page for these users.
    "admins": [],
    // Guest configuration
    "guestConfig": {
      // Endpoint for the guest login. No need to change this
      "routeEndpoint": "/auth/guest"
    },
    // Google configuration
    "googleConfig": {
      // Client ID from the Google Developer Console
      "clientID": "",
      // Client Secret from the Google Developer Console
      "clientSecret": "",
      // Endpoint for the google login
      "routeEndpoint": "/auth/google",
      // Callback URL for the google login
      "callbackURL": "/auth/google/redirect"
    },
    // Apple configuration
    "appleConfig": {
      // It is the service id name
      "clientID": "",
      // Your Apple developer team ID
      "teamID": "",
      // Key ID
      "keyID": "",
      // Private key file location
      "privateKeyLocation": "./keys/apple-key.p8",
      "callbackURL": "/auth/apple/redirect",
      "routeEndpoint": "/auth/apple"
    },
    // JWT configuration
    "jwtConfig": {
      // The issuer of the JWT
      "issuer": "sage3app@gmail.com",
      // The audience of the JWT
      "audience": "sage3.app",
      // Public key location. Leave this alone
      "publicKey": "./keys/jwt_public.pem",
      // JWT Route endpoint
      "routeEndpoint": "/auth/jwt"
    },
    // CILogon configuration
    "cilogonConfig": {
      // Client ID from CILogon
      "clientID": "",
      // Client Secret from CILogon
      "clientSecret": "",
      // Endpoint for the cilogon login
      "routeEndpoint": "/auth/cilogon",
      // Callback URL for the cilogon login
      "callbackURL": "/auth/cilogon/redirect"
    }
  },
  // Namespace for signing UUID v5 keys: generate yours or https://www.uuidtools.com/generate/v4
  "namespace": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

### Status and problem solving

To check if the state of the system, you can use `docker` commands:

- List the docker images present on the system:

```
> docker images
REPOSITORY                     TAG       IMAGE ID       CREATED        SIZE
sage3/next                     arm64     f4a12118d9de   19 hours ago   2.81GB
jupyter/datascience-notebook   latest    0eec664fc1da   2 days ago     4.34GB
redis/redis-stack-server       latest    6e2ccdafd235   5 days ago     256MB
sage3/foresight                arm64     5e0d6c0a484c   10 days ago    1.32GB
```

- Check system status

```
> docker ps
CONTAINER ID   IMAGE                             COMMAND                  CREATED        STATUS                  PORTS                      NAMES
904b5100f02e   sage3/foresight:arm64             "python proxy.py"        18 hours ago   Up 18 hours                                        sage3-10-python-1
4c28afb5774a   sage3/next:arm64                  "docker-entrypoint.s…"   18 hours ago   Up 4 hours (healthy)    0.0.0.0:443->443/tcp       sage3-10-node-server-1
df5c2ded42d9   jupyter/datascience-notebook      "tini -g -- /conf/st…"   18 hours ago   Up 18 hours (healthy)   0.0.0.0:4443->8888/tcp     sage3-10-jupyter-1
be99c7f9d29e   redis/redis-stack-server:latest   "redis-server /conf/…"   18 hours ago   Up 18 hours             127.0.0.1:6379->6379/tcp   sage3-10-redis-server-1
```

- See logs of a container

```
> docker logs sage3-10-node-server-1
Mode> production
HTTPS> listening on port 443
Google Login> Setup done
Apple Login> Setup done
JWT> Login setup done
Guest Login> Setup done
CILogon Login> Setup done
...
```

## Services

### Google Login

To enable Google Login for users from the Login page you must setup a Google Cloud account. Google OAuth is a free service that allows users to sign into SAGE3 with their Google Accounts.

1. Login to your Google account from the [Google Cloud Platform](https://cloud.google.com/) website.

2. Click `Console` in the upper right corner.

<img src="https://user-images.githubusercontent.com/19752298/220174990-6c6e0403-c080-4b01-97dd-c276bdfc7caf.png" alt="arch-detailed"  height="100"  />
<br />
<br />

3. Create a `New Project` from the `Manage Resources` page. Can be found using the search box at the top of the page.

<img src="https://user-images.githubusercontent.com/19752298/220175501-4015e780-f944-446f-bc14-d20bdeea2016.png"  height="100" />
<br />
<br />

4. Click `CREATE PROJECT`.

<img src="https://user-images.githubusercontent.com/19752298/220175717-04355645-d9ce-47de-bc9b-6d504fc5cc31.png"  height="100" />
<br />
<br />

5. Enter the information and click `Create`. (The information here is just organization/hierarchy information.) It might take a few minutes for it to be created.

<img src="https://user-images.githubusercontent.com/19752298/220175865-9d8460a5-eefc-40c1-93b2-7425c2c92511.png"  height="320" />

6. Go back to the homepage by clicking the Google Cloud icon in the upper left corner.

7. From the drop down menu at the top of the page select your newly created project.

<img src="https://user-images.githubusercontent.com/19752298/220176270-a99e4da6-95c1-487d-8095-8b5a8f5db6e0.png"  height="50" />
<br />
<br />

8. Open the `Credentials` page from the main dropdown menu.

<img src="https://user-images.githubusercontent.com/19752298/220176765-5e054ba4-9eb2-485e-a4ad-6cb38f517ab2.png"  height="300" />
<br />
<br />

9. Click `Create Credentials` and select `OAuth client ID`

<img src="https://user-images.githubusercontent.com/19752298/220177297-d41bb7a5-9d9d-41c3-8910-50a77e5cba3b.png"  height="320" />
<br />
<br />

10. If it requests to `Configure Consent Screen` click the button. If not continue to step 15.

11. OAuth Consent Screen. Select External and click create. Enter the information below. All the other fields can be left blank.

- **App name:** The Name of the SAGE3 Server.
- **User support email:** The email of the person managing your SAGE3 server.
- **Authorized Domain:** The `domain` of your SAGE3 Server. (Ex. For `https://sage3.manoa.hawaii.edu` it is `hawaii.edu`)
- **Developer contact information:** The email of the person managing your SAGE3 server.

12. Scopes. Click `ADD OR REMOVE SCOPES` and select `../auth/userinfo.email` and `../auth/userinfo.profile` then click `UPDATE`. Then click `SAVE AND CONTINUE`

<img src="https://user-images.githubusercontent.com/19752298/220178116-a4ca5ae1-c1a5-4da8-a4e5-21256484cfb3.png"  height="300" />
<br />
<br />

13. Test Users. Click `SAVE AND CONTINUE`

14. Summary. Click `BACK TO DASHBOARD`

15. Create OAuth client ID.

- **Application Type:** `Web application`.
- **Name:** The name of your OAuth 2.0 client. This name is only used to identify the client in the console and will not be shown to end users.
- **Authorized JavaScript origin:** Click `ADD URI` and enter you server's URL. (Ex. `https://sage3.manoa.hawaii.edu`)
- **Authorized Redirect URIs:** Click `ADD URI` and enter you server's URL with the route `/auth/google/redirect` attached. (Ex. `https://sage3.manoa.hawaii.edu/auth/google/redirect`)

16. Click `CREATE` and you should be shown the following screen with your `CLIENT_ID` and `CLIENT_SECRET`.

<img src="https://user-images.githubusercontent.com/19752298/220179572-9c39ae47-40d9-468f-8365-e118ec722048.png"  height="300" />
<br />
<br />

17. Copy the `CLIENT_ID` and `CLIENT_SECRET` into the SAGE3 Server Configuration file located here: `/configurations/node/sage3-prod.hjson`. They should be copied in the `auth.googleConfig` fields under `clientID` and `clientSecret`.

18. Ensure within the SAGE3 Server Configuration you have `google` listed in the `auth.strategies` array.

Test logging into your SAGE3 server using the `Login with Google` button on the homepage.

<img src="https://user-images.githubusercontent.com/19752298/220174055-dc242c68-7e7c-4fcc-9b1b-d33d8fefd0ab.png" alt="arch-detailed"  height="300" />
<br />
<br />

### Apple Login

- Need an Apple Developer Account: https://developer.apple.com/account
- Documentation:
  - Official documentation: "Sign in with Apple JS" https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js
  - Module documentation: https://github.com/ananay/apple-auth/blob/master/SETUP.md
- You will need several items:
  - Create a new App ID:
    - Navigate down to "Capabilities", and select "Sign in with Apple".
    - ![app_id](https://github.com/SAGE-3/next/assets/5595452/ed60b9ea-7a6d-42a9-9b1a-37706bbd16f3)
    - ![app_id2](https://github.com/SAGE-3/next/assets/5595452/72e63b20-3588-4e89-bf3b-c95e7cff6bd9)
  - Create a service ID
    - Fill out the details, and click configure on "Sign in with Apple".
      - "Domains and Subdomains": the hostname of your server (e.g. `sage3.hawaii.edu`)
      - "Return URLs": the URL called back by Apple after login (e.g. https://sage3.hawaii.edu/auth/apple/redirect)
      - ![web Authentication Configuration](https://github.com/SAGE-3/next/assets/5595452/0d8ac501-c9ff-4500-80f8-c0820f51bfd9)
  - Create a key:
    - Go to the "Keys" section in your Developer account and create a key and configure on the "Sign in with Apple" option. Click continue and register. Click on `Download` (your only chance) and rename it `apple-key.p8`.
    - ![key](https://github.com/SAGE-3/next/assets/5595452/488a5f00-86f9-4ee7-9224-028c90a0bded)
- Configuring SAGE3:

```json5
    // Apple configuration
    "appleConfig": {
      // This is actually called the "Service ID" that you created in the 'Identifiers' section
      "clientID": "something com.sage3.blabla",
      // Your Apple developer team ID: 10-character string, upper-case letters and numbers
      "teamID": "XXXXXXXXXX",
      // keyID is the identifier for the private key you generated: 10-character string, upper-case letters and numbers
      "keyID": "XXXXXXXXXX",
      // Private key file location that you downloaded
      "privateKeyLocation": "./keys/apple-key.p8",
      // The URL that Apple will call back after login, no need to change
      "callbackURL": "/auth/apple/redirect",
      "routeEndpoint": "/auth/apple"
    },
```

### CILogon

To enable CILogon Login for users from the Login page you must request a CILogon. CILogon provides a standards-compliant OpenID Connect (OAuth 2.0) interface to federated authentication for cyberinfrastructure.

Instructions to do so are located here:

[CILogon OpenID Connect (OAuth 2.0)](https://www.cilogon.org/oidc)

To register, use this link: [CILogon Client Registration](https://cilogon.org/oauth2/register)

- **Client Name:** The Client Name is displayed to end-users on the Identity Provider selection page.
- **Contact Email:** This email address is used for operational notices regarding your client and for validating your affiliation. A mailing list address for your operations team is recommended.
- **Home URL:** URL of the Server (Ex. https://sage3.manoa.hawaii.edu)
- **Callback URLs:** To ensure CILogon redirects back to the SAGE3 server after the user logins, postfix your server URL with: `/auth/cilogon/redirect`. (Ex. https://sage3.manoa.hawaii.edu/auth/cilogon.redirect)
- **Client Type:** Confidential
- **Scopes:** Ensure `openid` and `email` are selected.
- **Refresh Tokens:** No

After Registering the Client you should be shown a `Client Identifier` and `Client Secret`.

<img src="https://user-images.githubusercontent.com/19752298/222251416-0080d9bb-dbde-4e23-94d0-5a7c10fc5302.PNG" alt="arch-detailed"  height="300" />

Copy this down somewhere safe. OpenID OIDC should email you at the `contact email` from above within a day or two to confirm your request has been approved.

With in the Server Configuration file `configurations/node/sage3-prod.hjson` under the `auth.cilogonConfig` paste the `Client Identifier` and the `Client Secret` into their respective fields. Also ensure the array `auth.strategies` contains `cilogon` to enable the feature.

Test logging into your SAGE3 server using the `Login with CILogon` button on the homepage.

<img src="https://user-images.githubusercontent.com/19752298/220174055-dc242c68-7e7c-4fcc-9b1b-d33d8fefd0ab.png" alt="arch-detailed"  height="300" />
<br />
<br />

Which should redirect to a page that looks like:

<img src="https://user-images.githubusercontent.com/19752298/220174174-f25e1d05-4880-4f71-a498-668f81accae8.png" alt="arch-detailed"  height="400" />
<br />
<br />

### Twilio

[Twilio](https://www.twilio.com) provides programmable communication tools for handling the Screenshare portion of SAGE3. It's an affordable option and allows multiple screenshares within board. SAGE3 uses Twilio's `Video Groups` and more information about it can be found [here](https://www.twilio.com/en-us/video/pricing).

To enable screen sharing on your SAGE3 server:

1. Signup for a Twilio Account. [Twilio Registration](https://www.twilio.com/try-twilio)

2. Verify your account.

3. After creating you should be shown the page below. Select:

- `Video`
- `Other`
- `With code`
- `JavaScript`
- `No, I want to use my own hosting service`

Then click `Get Started with Twilio`.

<img src="https://user-images.githubusercontent.com/19752298/220181384-77a0e96e-45a3-4c8b-99f9-5de281399b43.png" alt="arch-detailed"  height="500" />
<br />
<br />

4. Navigate to the `Auth Token & API Keys`

<img src="https://user-images.githubusercontent.com/19752298/220181596-28c7b1c8-1531-4604-9a07-5fb2ff8df734.png" alt="arch-detailed"  height="500" />
<br />
<br />

5. Click `Create API key`

6. Fill in the form.

- **Friendly name:** A friendly name for this `API Key` that shows in the Twilio console.
- **Region:** Select the region that is closest to the majority of your SAGE3 users.
- **Key type:** Standard

<img src="https://user-images.githubusercontent.com/19752298/220181925-d4630a63-115b-4f0b-aa5a-da07da238b1c.png" alt="arch-detailed"  height="300" />
<br />
<br />

7. You will then be shown your `SID` and `Secret`. Copy these down somewhere safe. Click `Done`.

8. Navigate to the `Auth Token & API Keys`

9. Under `Live credentials` copy down the `Account SID`.

10. You will now have three keys/tokens. `Account SID`, `SID`, and `Secret`.

11. Copy these keys/tokens to the SAGE3 Server Configuration file located `/configurations/node/sage3-prod.hjson`. Under the `services.twilio` enter the three keys/tokens into the following fields:

- accountSid: `Account SID`
- apiKey: `SID`
- apiSecret: `Secret`

12. Ensure the "Screenshare" app is enabled by adding "Screenshare" to the `features.apps` array in the SAGE3 Server Configuration file located `/configurations/node/sage3-prod.hjson`.
