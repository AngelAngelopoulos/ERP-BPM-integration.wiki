Before using the command to build the function, check the .yml file and make some modifications.

The file looks like the following:

```
version: 1.0
provider:
  name: openfaas
  gateway: 
functions:
  arrive-message:
    lang: node12
    handler: ./arrive-message
    image: 
```

In the gateway part, the address where you have OpenFaas is placed (see this section for more information).
In the image section, the docker hub user is placed before the function name as follows:
user / arrive-message: latest

