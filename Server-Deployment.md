## Requirements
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

## Installation

### Windows
- Install Windows Subsystem for Linux WSL
  - [WSL Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install)
- Install Docker within WSL subsystem
- Install OpenSSL and NodeJS with WSL subsystem
- Download SAGE3 Package
  - [Download](https://drive.google.com/file/d/1ILDxFNR4dEpEWqoRBdcRqZ49Ql-wkBra/view?usp=sharing)

### MacOS
- Install Docker Desktop
  - [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Install OpenSSL and NodeJS
- Download SAGE3 Package
  - [Download](https://drive.google.com/file/d/1xaT-kTt0lb_m86wzmkmrZrq7SEmBwCn-/view?usp=sharing)

```
# extract tar
tar xvfz SAGE3-1.0-linux-arm64.tgz
# change folder
cd SAGE-1.0
# check docker is fine
docker -v
docker ps


# setup SSL and JWT token
cd configurations/node/keys
# generate self-signed certificate
# optionally copy your own certificates in that folder
# add server name or IP address in the 'servers' variable in the script
# by default generate certs for HOSTNAME, localhost and 127.0.0.1
# or export HOSTNAME variable
export HOSTNAME=myserver.example.com
./genSSL-mac
# generate JWT token certificates (jwt_private.pem  jwt_public.pem)
./genJWT_keys.sh
# generate one (or multiple) token to give developers
# produce a 'token.json' file
./genJWT_token.sh
# get back to the installation folder
cd ../../../
# setup the jupyter SSL certificates

# or copy again your own SSL certificates
cp configurations/node/keys/myserver-server.crt             configurations/jupyter/conf/keys/certificate.crt
cp configurations/node/keys/myserver-server.key             configurations/jupyter/conf/keys/private-key.key


# Edit .env file to set variables for your installation
# token value copied without “” from: configurations/node/keys/token.json
vim .env
 HOST=
 FUNCX_SDK_CLIENT_ID=
 FUNCX_SDK_CLIENT_SECRET=
 ROOM_NAME=Data Science
 TOKEN=

# Pull the docker images (might takes a while)
docker compose pull
# on some system, command might be 'docker compose pull'
# Results:
# Pulling redis-server ... done
# Pulling node-server  ... done
# Pulling python       ... done
# Pulling jupyter      ... done


# Check that the images at downloaded
docker images
# REPOSITORY                     TAG
# jupyter/datascience-notebook   latest
# sage3/next                     amd64
# python                         3.9-bullseye
# redis/redis-stack-server       latest
```

### Ubuntu
- Install Docker Desktop
  - [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Install OpenSSL and NodeJS
- Download SAGE3 Package
  - [Download](https://drive.google.com/file/d/1ILDxFNR4dEpEWqoRBdcRqZ49Ql-wkBra/view?usp=sharing)

```
# extract tar
tar xvfz SAGE3-1.0-linux-amd64.tgz
# change folder
cd SAGE3-1.0
# check docker is fine
docker -v
docker ps


cd configurations/node/keys

# setup SSL - only when using self-signed certificates.
# SKIP to next section if you have valid SSL certificates
# BUT copy your own SSL certificates in the ‘keys’ folder
# Add server name or IP address in the 'servers' variable in the script
# (genSSL-linux) It generates certs for HOSTNAME, localhost
# and 127.0.0.1
# or export HOSTNAME variable
# Ubuntu: might need to install libnss3-tools (apt-get install libnss3-tools)
export HOSTNAME=myserver.example.com

./genSSL-linux

# Setup JWT token
# generate JWT token certificates (jwt_private.pem  jwt_public.pem)
./genJWT_keys.sh



# Generate one (or multiple) token to give developers
# It produces a 'token.json' file
# Depends on Nodejs being already installed. Otherwise, do:
# curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
# sudo apt-get install -y nodejs

./genJWT_token.sh


# get back to the installation folder
cd ../../../
# setup the jupyter SSL certificates
# or copy again your own SSL certificates
cp configurations/node/keys/myserver-server.crt             configurations/jupyter/conf/keys/certificate.crt
cp configurations/node/keys/myserver-server.key             configurations/jupyter/conf/keys/private-key.key


# enable folder permissions between docker and host
chmod a+rxw configurations/jupyter/conf
chmod a+rwx configurations/jupyter/notebooks/boards/

# Edit .env file to set variables for your installation
# The TOKEN value should be copied without “” from:
# configurations/node/keys/token.json
# HOST value is the fully qualified name of your host, i.e host.domain.com
vim .env
 HOST=
 FUNCX_SDK_CLIENT_ID=
 FUNCX_SDK_CLIENT_SECRET=
 ROOM_NAME=Data Science
 TOKEN=

# Pull the docker images (might takes a while)
docker-compose pull
# on some system, command might be 'docker compose pull'
# Results:
# Pulling redis-server ... done
# Pulling node-server  ... done
# Pulling python       ... done
# Pulling jupyter      ... done


# Check that the images at downloaded
docker images
# REPOSITORY                     TAG
# jupyter/datascience-notebook   latest
# sage3/next                     amd64
# sage3/foresight                amd64
# redis/redis-stack-server       latest
```

## Config File

## Google 

## CI Logon

## Twilio

