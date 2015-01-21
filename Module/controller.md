# Introduction

Controllers are accessible as soon as they are in the *controllers* folder

# Convention

## Folders

By convention, every controller in the *controllers* folder are considered as view controllers whereas controllers in the *controllers/api* folder are considered as API controllers.

Views have to be placed in the *views folder*.

## Defaults

The default controller has to be named *home* and its default method has to be either *index* if this is a view controller or *get* if this is an API controller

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

# Making a controller

Every controller will exports its available methods to module.exports as an object.

## View controller

As mentioned above, the default method on a view controller has to be named index. Here is an example of a view controller displaying its associated view.

```js
module.exports={
	index:function(){
		return this.view();
	},
}
```

The `this.view()` will look for a view following the pattern : views/*controllerName*/index.*viewEngineExtension*.

Many view engines are supported :

|view engine| extension |
|---|---|
|ejs|.ejs|
|jade|.jade|
|jazz|.jazz|
|bliss|.js.html|

## API Controller

As mentioned above, an API controller will be placed by convention in the folder controllers/api. Here is an example of an wake on lan API controller :

```js
module.exports={
    get:function(id, callback)
    {
        console.log('waking up '+id);
        require('wake_on_lan').wake(id, function(error){
            console.log('sent packet');
            console.log(error);
            if(error)
                callback(error);
            else
                callback(200);
        });
     },
 }; 
```