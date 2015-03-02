# Global





* * *

## Class: Start
Load required libraries and start playing script from paramsBroker

### Start.loadAndRun(config) 

Load required libraries and start playing script from paramsBroker

**Parameters**

**config**: `Object`, Lazy links configuration object


### Start.playScriptFromParamsBroker() 

Get script path and play it


### Start.getTargetScriptUrl() 

Get script path from web element with id: 'paramsBroker' attribute 'value'

**Returns**: `String`, full path to script, which will be played


## Class: Configuration
Load configurationif exists configuration file loads from them, overwise	create file configuration file and loads from them

### Configuration.getConfiguration() 

Load configurationif exists configuration file loads from them, overwise	create file configuration file and loads from them

**Returns**: `Object`, configuration

### Configuration.openFile(fileName) 

Open file

**Parameters**

**fileName**: `String`, file name

**Returns**: `File`, file

### Configuration.readFile(fileName) 

Read file from profile folder

**Parameters**

**fileName**: `String`, file name

**Returns**: `String`, file content

### Configuration.writeToFile(file, fileContent) 

Write content to file

**Parameters**

**file**: `File`, opened file

**fileContent**: `String`, content


### Configuration.pathToUrl(path) 

Convert path to URL

**Parameters**

**path**: `String`, absolute path to file

**Returns**: `String`, URL

### Configuration.loadResource(url, applyToGlobal) 

Load resource file

**Parameters**

**url**: `String`, full path to file name

**applyToGlobal**: `Boolean`, if true then inject loaded script to global scope

**Returns**: `String`, loaded resource

### Configuration.log(text) 

Print text to console, if DEBUG_MODE = true

**Parameters**

**text**: `String`, text to show


### Configuration.logStyled(text) 

Print styled text to console, if DEBUG_MODE = true

**Parameters**

**text**: `String`, text to show


### Configuration.logError(text) 

Print error to console and imacros message window, ingonring DEMUG_MODE flag

**Parameters**

**text**: `String`, text to show




* * *










