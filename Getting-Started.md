## Get Rosette API Access
Before you start, make sure you have a Rosette API key. Head to [developer.rosette.com](http://developer.rosette.com) to start your 30-day trial of the Rosette API. Check out the documentation first, then find your **API key** in your developer portal and make sure it is passed in as a parameter every time your code opens an API connection. 

## Install from NPM
Install the module with: `npm install rosette-api`


## Run the language detection example
```javascript
var rosette-api = require('rosette-api');

var api = new Api(API_KEY);
var endpoint = "language";
var content = "Por favor Señorita, says the man.";
api.parameters.content = content;

api.rosette(endpoint, function(err, res){
	if(err){
		console.log(err);
	} else {
		console.log(JSON.stringify(res, null, 2));
	}
});
```
Voila! You should see the JSON output from the server indicating Spanish as the top result.

## Additional Examples
See [examples](examples) for how to call each Rosette API endpoint using the binding. If you are familiar with [Docker](https://www.docker.com/), see the [docker directory](https://github.com/rosette-api/nodejs/tree/develop/docker) for a docker image to run all the examples.

## Additional Information
See [Rosette API site](https://developer.rosette.com/) or [Rosette API Support](http://support.rosette.com).