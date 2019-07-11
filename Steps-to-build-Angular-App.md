# Step1: Edit Package.json file:

1. In your package.json, copy below 4 items from devDependencies to dependencies:

image

1. Add Node and NPM engines

1. In package.json, change the “start” command to node server.js so it becomes:
"start": "node server.js"

# Step2: Install Express server
1. Install Express server by running: npm install express path --save

# Step3: Create Sever.js file

1. Create a server.js file in the root of the application and paste the following code.

# Step4: Create Procfile
