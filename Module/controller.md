# Introduction

Controllers are accessible as soon as they are in the *controllers* folder

# Convention

## Defaults

The default controller has to be named *home* and its default method has to be either *index* if this is a view controller or *get* if this is an api controller

## Special Parameters

### id
Any controller having an *id* parameter will get its value from the route. For example, imagine an API controller named *toto.js* containing a method *index(id)*. If the controller is accessed through the route /api/toto/10, then the *id* parameter value will be 10.

### body
Any controller having a *body* parameter will get its value from the body of the request. Obviously, it the request is a get request, it will be undefined.

### callback
Any controller having a *callback* parameter will get a callback to send the appropriate content. This way, you can use an API controller without being dependent on whether you call the API from a web request or from another file.

### routevalues
Any controller having a *routevalues* parameter will get its value set to an object containing all the keys defined in the route and all the associated values.

### Other parameters
Any other parameters will be set matching the parameter name and the name in the query string or in the route if you used a custom route to define your controller