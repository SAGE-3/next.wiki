# Requirements
- Windows, MacOS, or Linux
- Docker
- Fully Qualified Domain Name (FQDN)
  - i.e. A hostname recognized on a public network or your institutions private network
    - Ex. myserver.mycompany.com
    - Ex. myserver.cs.university.edu
- SSL Certificates for server
- Optional
  - Google OAuth Credentials
  - CILogin OAuth Credentials
  - Twilio API Registration

# Installation

## Windows

1. Install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/) 

2. Install Windows Subsystem for Linux WSL using distribution Ubuntu 22.04

```
// Open Powershell
wsl --install -d Ubuntu22.04
```

3. Install NVM within the WSL subsystem
```
// Open Powershell and switch to WSL
wsl

// Ensure Curl is installed
sudo apt-get install curl

// Curl the NVM Installer
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash

// Close Powershell and reopen to verify NVM installed
command -v nvm
```

3. Install NodeJS within the WSL subsystem

```
// Open Powershell and switch to WSL
wsl

// Install Node v18.xx
nvm install v18
```  

4. Download the [SAGE3 Server Package](https://drive.google.com/file/d/1ILDxFNR4dEpEWqoRBdcRqZ49Ql-wkBra/view?usp=sharing) and extract it within the WSL subsystem

```
// Open Powershell and switch to WSL
wsl

// Move the downloaded file to your user's home folder
mv SAGE3-1.0-linux-amd64.tgz ~
cd ~

// Extract file
tar xvfz SAGE3-1.0-linux-amd64.tgz
cd SAGE3-1.0
```

5. Copy your SSL Certificates to the configurations folder. There should be two files, your PRIVATE key and the CERTIFICATE file

```
// Open Powershell and switch to WSL
wsl

// Copy SSL Certs to the SAGE3 Keys folder. Remember these names for a later step.
cp PRIVATE_KEY_FILE ~/SAGE3-1.0/configurations/node/keys
cp CERTIFICATE_FILE ~/SAGE3-1.0/configurations/node/keys
```

6. Copy the SSL Files to the JupyterLab Folder
```
// Open Powershell and switch to WSL
wsl

// Change to the SAGE3 Server Directory
cd ~/SAGE3-1.0

// Copy SSL Files
cp ./configurations/node/keys/PRIVATE_KEY_FILE ./configurations/jupyter/conf/keys/private-key.key 
cp ./configurations/node/keys/CERTIFICATE_FILE ./configurations/jupyter/conf/keys/certificate.crt 
```

7. Generate JWT Keys and Token
```
// Open Powershell and switch to WSL
wsl

// Switch to the SAGE3 Node Keys Directory
cd ~/SAGE3-1.0/configurations/node/keys

// Generate JWT Keys and Token
./genJWT_keys.sh
./genJWT_token.sh
```

8. Edit the `.env` File
```
// Open Powershell and switch to WSL
wsl

// Change directory to the SAGE3 Server Folder
cd ~/SAGE3-1.0

// Edit .env file with your preferred editor
vim .env
HOST=YOUR_SERVERS_HOST_NAME
FUNCX_SDK_CLIENT_ID=
FUNCX_SDK_CLIENT_SECRET=
TOKEN= # token value copied without “” from: configurations/node/keys/token.json
```

9. Edit the Configuration file `sage3-prod.hjson`
```
// Open Powershell and switch to WSL
wsl

// Change directory to the SAGE3 Server Node Folder
cd ~/SAGE3-1.0/configurations

// Edit the sage3-prod.hsjon file with your preferred editor
// The file is documented with instructions.
vim sage3-prod.hjson
```

10. Start Docker Desktop within Windows

11. Pull the Docker Images
```
// Open Powershell and switch to WSL
wsl

// Change to the SAGE3 Server Directory
cd ~/SAGE3-1.0

// Pull images
docker compose pull

// Might take a while but results should be:
# Pulling redis-server ... done
# Pulling node-server  ... done
# Pulling python       ... done
# Pulling jupyter      ... done
```

12. Start the Server
```
// Open Powershell and switch to WSL
wsl

// Change to the SAGE3 Server Directory
cd ~/SAGE3-1.0

// Start Server
./GO

// To Stop the Server 
./STOP
```
## MacOS

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)

2. Install OpenSSL and NodeJS

3. Download [SAGE3 Package](https://drive.google.com/file/d/1xaT-kTt0lb_m86wzmkmrZrq7SEmBwCn-/view?usp=sharing)

4. Extract tar
```
tar xvfz SAGE3-1.0-linux-arm64.tgz
```

5. Change folder
```
cd SAGE-1.0
```

6. Check to see if Docker is running
```
docker -v
docker ps
```

7. Setup SSL
```
cd configurations/node/keys
# generate self-signed certificate
# optionally copy your own certificates in that folder
# add server name or IP address in the 'servers' variable in the script
# by default generate certs for HOSTNAME, localhost and 127.0.0.1
# or export HOSTNAME variable
export HOSTNAME=myserver.example.com
./genSSL-mac
```

8. Setup JWT Tokens
```
# generate JWT token certificates (jwt_private.pem  jwt_public.pem)
./genJWT_keys.sh
# generate one (or multiple) token to give developers
# produce a 'token.json' file
./genJWT_token.sh
```

9. Setup the Jupyter SSL certificates
```
# get back to the installation folder
cd ../../../
# Copy SSL certificates
cp configurations/node/keys/myserver-server.crt configurations/jupyter/conf/keys/certificate.crt
cp configurations/node/keys/myserver-server.key configurations/jupyter/conf/keys/private-key.key
```

10. Edit .env file to set variables for your installation
```
vim .env
 HOST=
 FUNCX_SDK_CLIENT_ID=
 FUNCX_SDK_CLIENT_SECRET=
 ROOM_NAME=Data Science
 TOKEN= # token value copied without “” from: configurations/node/keys/token.json
```

11. Pull the docker images (might takes a while)
```
docker compose pull
# on some system, command might be 'docker compose pull'
# Results:
# Pulling redis-server ... done
# Pulling node-server  ... done
# Pulling python       ... done
# Pulling jupyter      ... done
```

12. Check that the images at downloaded
```
docker images
# REPOSITORY                     TAG
# jupyter/datascience-notebook   latest
# sage3/next                     amd64
# python                         3.9-bullseye
# redis/redis-stack-server       latest
```

## Ubuntu
- Install Docker Desktop
  - [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Install OpenSSL and NodeJS
- Download SAGE3 Package
  - [Download](https://drive.google.com/file/d/1ILDxFNR4dEpEWqoRBdcRqZ49Ql-wkBra/view?usp=sharing)

# Config File

The Server Configuration file is located here: `/configurations/node/sage3-prod.hsjon`.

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
    }
  }, 

  // How to enable/disable some features for safety
  "features": {
    // Enable Plugins. Allows uploading of Webapps.
    plugins: true, 
    // Which Apps to enable.  Available Apps: 
    // ChartMaker, Leaflet, JupyterLab, Notepad, SageCell, KernelDashboard, Stickie, Screenshare, Webview
    apps: ["ChartMaker", "Leaflet", "Notepad", "SageCell", "KernelDashboard", "Stickie", "Screenshare", "Webview"],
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
  // Namespace for signing uuid v5 keys. Change to a unique value.
  "namespace": "XXX"
}
```

# Google Login

To enable Google Login for users from the Login page you must setup a Google Cloud account. Google OAuth is a free service that allows users to sign into SAGE3 with their Google Accounts.


1. Login to your Google account from the [Google Cloud Platform](https://cloud.google.com/) website.

2. Click `Console` in the upper right corner.

<img src="https://user-images.githubusercontent.com/19752298/220174990-6c6e0403-c080-4b01-97dd-c276bdfc7caf.png" alt="arch-detailed"  height="100" />

3. Create a `New Project` from the `Manage Resources` page. Can be found using the search box at the top of the page. 

<img src="https://user-images.githubusercontent.com/19752298/220175501-4015e780-f944-446f-bc14-d20bdeea2016.png"  height="100" />

4. Click `CREATE PROJECT`.

<img src="https://user-images.githubusercontent.com/19752298/220175717-04355645-d9ce-47de-bc9b-6d504fc5cc31.png"  height="100" />

5. Enter the information and click create. (The information here is just organization/hierarchy information.) It might take a few minutes for it to be created.

<img src="https://user-images.githubusercontent.com/19752298/220175865-9d8460a5-eefc-40c1-93b2-7425c2c92511.png"  height="300" />

6. Go back to the homepage by clicking the Google Cloud icon in the upper left corner.

7. From the drop down menu at the top of the page select your newly created project.

<img src="https://user-images.githubusercontent.com/19752298/220176270-a99e4da6-95c1-487d-8095-8b5a8f5db6e0.png"  height="100" />

8. Open the `Credentials` page from the main dropdown menu.

<img src="https://user-images.githubusercontent.com/19752298/220176765-5e054ba4-9eb2-485e-a4ad-6cb38f517ab2.png"  height="300" />

9. Click `Create Credentials` and select `OAuth client ID`

<img src="https://user-images.githubusercontent.com/19752298/220177297-d41bb7a5-9d9d-41c3-8910-50a77e5cba3b.png"  height="300" />

10. If it requests to `Configure Consent Screen` click the button. If not continue to step 15.

11. OAuth Consent Screen. Select External and click create. Enter the information below. All the other fields can be left blank.

- **App name:**  The Name of the SAGE3 Server.
- **User support email:** The email of the person managing your SAGE3 server.
- **Authorized Domain:** The `domain` of your SAGE3 Server. (Ex. For `https://sage3.manoa.hawaii.edu` it is `hawaii.edu`)
- **Developer contact information:** The email of the person managing your SAGE3 server.

12. Scopes. Click `ADD OR REMOVE SCOPES` and select `../auth/userinfo.email` and `../auth/userinfo.profile` then click `UPDATE`. Then click `SAVE AND CONTINUE`

<img src="https://user-images.githubusercontent.com/19752298/220178116-a4ca5ae1-c1a5-4da8-a4e5-21256484cfb3.png"  height="300" />

13. Test Users. Click `SAVE AND CONTINUE`

14. Summary. Click `BACK TO DASHBOARD`

15. Create OAuth client ID. 

- **Application Type:** `Web application`.  
- **Name:** The name of your OAuth 2.0 client. This name is only used to identify the client in the console and will not be shown to end users.
- **Authorized JavaScript origin:** Click `ADD URI` and enter you server's URL. (Ex. `https://sage3.manoa.hawaii.edu`)
- **Authorized Redirect URIs:** Click `ADD URI` and enter you server's URL with the route `/auth/google/redirect` attached. (Ex. `https://sage3.manoa.hawaii.edu/auth/google/redirect`)

16. Click `CREATE` and you should be shown the following screen with your `CLIENT_ID` and `CLIENT_SECRET`. 

<img src="https://user-images.githubusercontent.com/19752298/220179572-9c39ae47-40d9-468f-8365-e118ec722048.png"  height="300" />


17. Copy the `CLIENT_ID` and `CLIENT_SECRET` into the SAGE3 Server Configuration file located here: `/configurations/node/sage3-prod.hjson`. They should be copied in the `auth.googleConfig` fields under `clientID` and `clientSecret`. 

18. Ensure within the SAGE3 Server Configuration you have `google` listed in the `auth.strategies` array.

Test logging into your SAGE3 server using the `Login with Google` button on the homepage.

<img src="https://user-images.githubusercontent.com/19752298/220174055-dc242c68-7e7c-4fcc-9b1b-d33d8fefd0ab.png" alt="arch-detailed"  height="300" />

# CILogon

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

After Registering the Client you should be shown a `SECRET` key. Copy this down somewhere safe. OpenID OIDC should email you at the `contact email` from above within a day or two to confirm the registration and provide a `CLIENT_ID`.

With in the Server Configuration file `configurations/node/sage3-prod.hjson` under the `auth.cilogonConfig` paste the `SECRET` and the `CLIENT_ID` in their respective fields. Also ensure the array `auth.strategies` contains `cilogon` to enable the feature. 

Test logging into your SAGE3 server using the `Login with CILogon` button on the homepage.

<img src="https://user-images.githubusercontent.com/19752298/220174055-dc242c68-7e7c-4fcc-9b1b-d33d8fefd0ab.png" alt="arch-detailed"  height="300" />

Which should redirect to a page that looks like: 

<img src="https://user-images.githubusercontent.com/19752298/220174174-f25e1d05-4880-4f71-a498-668f81accae8.png" alt="arch-detailed"  height="400" />







# Twilio

# Custom Branch Deployment

