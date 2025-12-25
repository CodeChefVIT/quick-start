Resources to quickly get started and running for different domains.

## Table of Contents

- [Node](#node)
- [FE (Next JS)](#fe-next-js)
- [BE](#be)
- [WSL (Windows Subsystem for Linux)](#wsl-windows-subsystem-for-linux)
- [Docker](#docker)
- [AI , LLMs , MCP](#ai--llms--mcp)

## Node

1. Install nodeJS and npm:

a) For windows:

1.  Go to [nodeJS's official website](https://nodejs.org/en/download) and scroll down to the "Or get a prebuilt Node.js®" section. Click the "Windows Installer (.msi)" button to download the installer.

2.  Double click the downloaded .msi file, give administrator permissions if asked and click "next" to every prompt until "finish" comes up.

3.  Right click the windows icon which would open up a list of options. Select "Windows Powershell(Admin)" or the "Terminal(Admin)" option from the list. Copy and paste the following command:

```sh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
```

<!-- Update the below part to get data from the node js website-->

b) For MacOS:
Open your terminal and paste the following:

```sh
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# Download and install Node.js:
nvm install 22

# Verify the Node.js version:
node -v # Should print "v22.13.0".

nvm current # Should print "v22.13.0".

# Verify npm version:
npm -v # Should print "10.9.2".
```

c) For Linux:
Open your terminal and paste the following:

```sh
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 24

# Verify the Node.js version:
node -v # Should print "v24.11.1".

# Verify npm version:
npm -v # Should print "11.6.2".
```

## FE (Next JS)

1. Check installation of node using the following command :
   `node -v #Should print "v24.11.1" or something along those lines`
1. Init a next JS app using npx create-next-app@latest my-app --yes
1. cd my-app
1. npm run dev
1. Then you'll have a thing running on localhost:3000
1. There's a page.tsx file which is the entry point of ur app
1. Read and understand it. Modify it a little bit. Understand it properly
1. After that make a weather app using any resources you can find
1. After that you'll start growing yourself

## BE

1. Install go from https://go.dev/doc/install
1. Get a backend server running that returns pong when you visit http://localhost:8080/ping
1. Create a GET route that takes in city name and returns the current weather by fetching it from posgres DB
1. Create a POST route that takes in the weather data and makes a entry of the city.
1. Create a DELETE route that deletes the weather entry of a city.

You can use all the resources available online, youtube tutorials/videos, GPT, go docs anything to create it.
Bonus: Host this application in docker.

## WSL (Windows Subsystem for Linux)

1. Install WSL by running the following command in PowerShell in administrator mode by right-clicking and selecting "Run as administrator"

```sh
wsl --install
```

2. Verify the installation using the following command

```sh
wsl --version
```

Note:
You can also see the available distros that you can download using this command

```sh
wsl --list --online
```

If you want to install a specific distro you can do so by running the following command

```sh
wsl --install -d <DistroName>
```

## Docker

a) For Windows

1. Ensure that you have WSL install in your system if not following the WSL section.
2. Go to https://www.docker.com/get-started/ and install the msi
3. Double-click Docker Desktop Installer.exe to run the installer. By default, Docker Desktop is installed at C:\Program Files\Docker\Docker.
4. When prompted, ensure the Use WSL 2 instead of Hyper-V option on the Configuration page is selected.
5. Follow the instructions on the installation wizard to authorize the installer and proceed with the installation.
6. When the installation is successful, select Close to complete the installation process.
7. Lastly run docker desktop by searching for it in the search menu.
8. You can verify the installation by running the following command

```sh
docker run hello-world
```

b) For Linux (Ubuntu)

1. Set up the docker apt repository by copying and pasting this command

```sh
# Add Docker's official GPG key:

sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

2. Install the docker packages

```sh
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

3. Start the docker service with the following command

```sh
sudo systemctl start docker
```

4. You can verify the installation by running the following command

```sh
docker run hello-world
```

## AI , LLMs , MCP

1. A document has been carefully curated for beginners who want to understand LLMs and their architecture.
2. One can also gain understanding on MCPs and Agentic AI using the same.
3. Tab 1 has links to several resourceful youtube channels and courses (mostly free) to follow.
4. Tab 2 has Repos to understand ,decipher and get Hands-On with algorithms, ML and architectures.
5. Tab 3 has Research paper and Books to refer - try these only when you have basic understanding via tab 1 and 2.

   https://docs.google.com/document/d/1iPpHZxTIYEbuDfGO80aOoIZ85CNC_j5vGaXGW7n7k0g/edit?usp=sharing

## Frontend Task: API Integration and UI Rendering

1. Fetched posts from the API:
   https://jsonplaceholder.typicode.com/users/1/posts

2. Displayed the fetched posts in the frontend application.

3. Rendered the following for each post:
   - Title
   - Body

4. Added an additional image element above the rendered posts as part of the UI.

### Screenshot

<img width="1470" height="800" alt="posts" src="https://github.com/user-attachments/assets/1e49f2b4-6cdf-443c-8cd8-401fb351b463" />


