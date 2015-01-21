# Introduction

Domojs is initially a domotic project. As such project, it comes with a builtin device API. Each device has a name, type, commands, and potentially sub-devices.


# Structure

To define a new device type, you may add a device.js file in the root folder of your module. The device.js file will take care about declaring its new type on the predefined variable `deviceTypes`. Here is an example of a wake on lan device type :

```js
deviceTypes['wake on lan']={
    name:'wake on lan',
    onChange:function(){
        var device=$('<li class="form-group">')
            .append('<label class="col-sm-2 control-label" for="code">Mac Address</label>')
            .append('<div class="col-sm-10"><input class="form-control" placeholder="XX:XX:XX:XX:XX:XX" id="mac" name="mac"></select></div>')
            .appendTo('#commands');
        return 'dynamic';
    },
    onAdd:function(){
    }, 
    onSave:function(data){
        data.append('mac', $('#mac').val());
    },
    onServerSave:function(device, body){
        var ptType={
            commands:
            {
               'on':'/api/wol/'+body.mac,
            }
        };
        
        device.type='switch';
        var deviceToSave=$.extend({}, device);
        deviceToSave.prototype=ptType;
        $.extend(device, ptType);
    }
};
```

As domojs is a nodejs project, it can take advantage of it and use one file for both client and server side. On the client side, the `name`, `onChange`, `onAdd` and `onSave` members will be used. On the server side, `onServerSave` will be used.

## name

The `name` member is the name be displayed in the dropdown when you choose which type of device to add.

## onChange

The `onChange` member is the function that will be executed when the user chooses this device type in the dropdown.
The `onChange` function has to return either **dynamic** or **static**. Returning **dynamic** means the commands will not be specified by the user and that it comes as part of the device type. On the other hand, returning **static** lets the user add commands to the selected device. Each time the user wants to add a new command, the `onAdd` function will be called.

## onAdd

The `onAdd` member is the function that will be executed when the user clicks on the button to add a command. As mentioned previously, this button is available the device type is static.

## onSave

The `onSave` member is the function that will be executed when the user clicks on the save button. This is the place to retrieve all the fields you have added in the members `onChange` and `onAdd`. The `data` parameter is a [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData) object. You may use it to upload files.

## onServerSave

The `onServerSave` member is the function that will be executed when the server receives a device to save. You may use this method to change your device with dynamic commands (not statically defined by the user), add it some sub devices, ...

It has to be noted that every time a new device is added, the request body is saved to a file *devices.json* in the *modules/device* folder. This enables the server to remember the devices and register them again when restarting.