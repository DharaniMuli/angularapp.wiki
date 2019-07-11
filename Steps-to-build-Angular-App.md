# Step1: Edit Package.json file:

1. In your package.json, copy below 4 items from devDependencies to dependencies:

![](https://raw.githubusercontent.com/DharaniMuli/angularapp/master/Images/2.PNG)

1. Add Node and NPM engines

1. In package.json, change the “start” command to node server.js so it becomes:
"start": "node server.js"

![](https://raw.githubusercontent.com/DharaniMuli/angularapp/master/Images/1.PNG)

# Step2: Install Express server
1. Install Express server by running: npm install express path --save

# Step3: Create Sever.js file

1. Create a server.js file in the root of the application and paste the following code.

![](https://raw.githubusercontent.com/DharaniMuli/angularapp/master/Images/4.PNG)

# Step4: Create Procfile

![](https://raw.githubusercontent.com/DharaniMuli/angularapp/master/Images/3.PNG)
