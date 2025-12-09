Resources to quickly get started and running for different domains. Updated to work with the LLM age


## FE
1. Install nodeJS and npm: 

    a) For windows:

   1. Go to nodeJS's official website and scroll down to the "Or get a prebuilt Node.js®" section. Click the "Windows Installer (.msi)" button to download the installer.
   
   2. Double click the downloaded .msi file, give administrator permissions if asked and click "next" to every prompt until "finish" comes up.

   3. Right click the windows icon which would open up a list of options. Select "Windows Powershell(Admin)"  or the "Terminal(Admin)" option from the list. Copy the following command:
   
   ```Set-ExecutionPolicy -ExecutionPolicy RemoteSigned```

   and paste it in your terminal using CTRL+V.

  b) For MacOS:
      Open your terminal and paste the following:
  
      # Download and install nvm:curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
  
  
      # Download and install Node.js:
      nvm install 22
  
  
      # Verify the Node.js version: 
  
      node -v # Should print "v22.13.0". 
  
      nvm current # Should print "v22.13.0".
  
  
      # Verify npm version:
      npm -v # Should print "10.9.2".
  

  
  c) For Linux:
  Use nvm. We trust you guys to figure out the rest 🔥

2. After that init a next JS app using npx create-next-app@latest my-app --yes
3. cd my-app
4. npm run dev
5. Then you'll hv a thing running on localhost:3000
6. There's a page.tsx file which is the entry point of ur app
7. Read nd understand it. Modify it a little bit. Understand it properly
8. After that make a weather app using any resources u can find
9. After that you'll start growing urself

## BE
0. Install go https://go.dev/learn/ 
1. get a backend server running that returns pong when you visit http://localhost:8080/ping
2. Create a GET route that takes in city name and returns the current weather by fetching it from posgres DB
3. Create a POST route that takes in the weather data and makes a entry of the city.
4. Create a DELETE route that deletes the weather entry of a city.

You can use all the resources available online, youtube tutorials/videos, GPT, go docs anything to create it. 
Bonus: Host this application in docker.

## AI , LLMs , MCP
1. A document has been carefully curated for beginners who want to understand LLMs and their architecture.
2. One can also gain understanding on MCPs and Agentic AI using the same.
3. Tab 1 has links to several resourceful youtube channels and courses (mostly free) to follow.
4. Tab 2 has Repos to understand ,decipher and get Hands-On with algorithms, ML and architectures.
5. Tab 3 has Research paper and Books to refer - try these only when you have basic understanding via tab 1 and 2.

   
   https://docs.google.com/document/d/1iPpHZxTIYEbuDfGO80aOoIZ85CNC_j5vGaXGW7n7k0g/edit?usp=sharing
