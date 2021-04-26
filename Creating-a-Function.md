For this documentation, we will use Node 12.x (with openfaas templates) , but the Zeebe Library is available in Java and Javascript languages.

## Pre-requisites

To create a function (micro service) is necessary create a template function with openfaas, other ways are possibles but for this example this tool will be used.

To create a functions with open-faas:

```
faas-cli new <function-name> --lang <language>
```

Then, this generate an endpoint with an unique route, so, all of the code will be made in the <function-name>/handler.js

For first, we need install the following npm packages:

```
npm install zeebe-node -s
npm install body-parser -s
```

Next, we can create some code follow the [docs](https://github.com/camunda-community-hub/zeebe-client-node-js#get-topology)

## General Structure for a worker function

To create a node function and associates to task in Zeebe is necessary set up the credentials in the function execution, as the 
