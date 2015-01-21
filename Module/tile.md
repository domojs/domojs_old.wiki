# Introduction
Domojs has a web interface that aims to be modern. To do so, it allows you to have dynamic tiles on the home page.
![](2015-01-21_14-51-11.jpg)

# Structure

A tile can either be either static (img) or dynamic (javascript).

## Static tile

If you want to make a static tile, you just need to put a file named tile.png in the *assets* folder.

## Dynamic tile

A dynamic tile is just a [controller](controller) that will be named tile.js and placed in the *controllers* folder. This controller will expose an *index* method taking a *callback* parameter. When the controller has all the required information to build the tile, it will send it using the callback.

Here is an example of a weather tile. The tile takes advantage of an weather api implementation not detailed here.
```js
var api=require('./api/home.js');

module.exports={
	index:function(callback){
		api.get(function(current){
			if(!isNaN(current))
				return callback(current);
			api.forecast(1, function(forecast){
				if(!isNaN(forecast))
					return callback(forecast);
				callback({
					url:'#weather',
					subBlocks:[
						{background:'/assets/weather/img/'+current.current_observation.icon+'.svg', size:128, refresh:'parent', interval:3600},
						{text:current.current_observation.temp_c+'<sup>°C</sup>', size:128},
						{text:'Aujourd\'hui', size:128},
						],
						back:{background:'/weather/background', subBlocks:[
							{background:'/assets/weather/img/'+forecast.icon+'.svg', size:128, refresh:'parent', interval:3600},
							{text:forecast.low.celsius+'<sup>°C</sup>', size:128},
							{text:forecast.date.weekday, size:128 },
							{text:forecast.high.celsius+'<sup>°C</sup>', size:128},
							]}});
				});
		});
	},
}
```