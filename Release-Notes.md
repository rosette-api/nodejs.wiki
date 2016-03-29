## Critical Changes ##
These are modifications since the previous release that require changes in your calls to the binding.

### 1.0.0 ###
*  To send a file to the Rosette API, the nodejs binding now depends on an npm module called `multipart-stream`. Run `npm install` to install this to the node modules folder.
* The `/matched-name` and `/translated-name` endpoints have been renamed to `/name-similarity` and `/name-translation` in the Rosette API, so previous API users will need to change these calls in their node.js code. See https://developer.rosette.com/release-notes for more detailed API changes that will affect the functionality of your app.


## Internal Changes ##
These changes should not require modifications to your bindings calls, but represent major internal changes, often correlating to Rosette API functional changes indicated [here](https://developer.rosette.com/release-notes).


### 1.0.0 ###
* The `unit`, `contentType`, and `contentBytes` input parameters have been removed. Base64-encoded input should be sent as an input file.
* The `X-RosetteAPI-Request-Id` and `X-RosetteAPI-ProcessedLanguage` values have been added as response headers.
