# Global





* * *

### play(fileNameOrUrl) 

Play given iMacros (*.iim) or java script (*.js) file

**Parameters**

**fileNameOrUrl**: `String`, file name or full path



### playMacro(macros, value) 

Play iMacros script loaded from *.iim file or generated

**Parameters**

**macros**: `String`, imacros code line or lines

**value**: `String`, value will be added to line end



### include(fileNameOrUrl) 

Import java script and apply to global scope

**Parameters**

**fileNameOrUrl**: `String`, java script file name or full path



### load(fileNameOrUrl) 

Imports file and convert to javascript object

**Parameters**

**fileNameOrUrl**: `String`, json file name or full path

**Returns**: `Object`, java script object


### macros(macrosJsonNameOrUrl) 

Import macros json file and extend it using @see LLElement

**Parameters**

**macrosJsonNameOrUrl**: `String`, json file name of full path

**Returns**: `LLMacros`, java script object with tranformed all lines to @see {@link LLElement}'s


### getUrlParam(paramName, defaultValue) 

Return a parameter value from the target script URL parameters

**Parameters**

**paramName**: `String`, parameter name

**defaultValue**: `Object`, retunr default value if prameter not exists

**Returns**: `String`, return a parameter value from the current URL


### pause(message) 

Makes pause on script executionAdds 'PAUSE' macro code to generated macros

**Parameters**

**message**: `String`, Show message on iMacros display panel



### wait(sec, message) 

Adds wait line to macros

**Parameters**

**sec**: `Number`, seconds

**message**: `String`, Show message on iMacros display panel



## Class: Player
Play *.iim and *.js files

### Player.play(fileNameOrUrl) 

Play given iMacros (*.iim) or java script (*.js) file

**Parameters**

**fileNameOrUrl**: `String`, file name or full path


### Player.playMacro(macros, value) 

Play iMacros script loaded from *.iim file or generated

**Parameters**

**macros**: `String`, imacros code line or lines

**value**: `String`, value will be added to line end


### Player.waitWhileProcessing() 

Wait while page shows processing image


### Player.checkReturnedCode(retCode) 

Check returned imacros codesError and Return Codes: http://wiki.imacros.net/Error_and_Return_Codes

**Parameters**

**retCode**: `Number`, returned code


### Player.pauseOrStopExecution(retCode, err_message) 

Check returned imacros code and makes decision:	- Stops script execution when error appear OR	- Pauses script execution when error appear OR	- Ignore error and continiue script execution

**Parameters**

**retCode**: `Number`, imacros returned code

**err_message**: `String`, error message


### Player.saveVariable(macroLine) 

Saves value to given variable nameNote:	Play engine playing macros lines separately, one by one that is reason why macros commands: SET and EXTRACT not works To solve that problem please use functions: 'saveToVar' and 'valueFromVar'

**Parameters**

**macroLine**: `String`, macro line


### Player.replaceVariable(macroLine) 

Replace variable name to value on macroline

**Parameters**

**macroLine**: `String`, macro line

**Returns**: `String`, replaced macro line

### Player.getSavedVariableByName(varName) 

Gets saved object by given variable name

**Parameters**

**varName**: `String`, extracted variable name

**Returns**: `Object`, saved object with extracted value

### Player.changeRootScriptPath(targetScriptNameWithPath) 

Update root script path then play subscript

**Parameters**

**targetScriptNameWithPath**: `String`, script with path


### Player.showDiffTime(startTime) 

Shows time difference between script start time and finish time

**Parameters**

**startTime**: `Date`, script start date and time


### Player.include(fileNameOrUrl) 

Import java script and apply to global scope

**Parameters**

**fileNameOrUrl**: `String`, java script file name or full path


### Player.load(fileNameOrUrl) 

Imports file and convert to javascript object

**Parameters**

**fileNameOrUrl**: `String`, json file name or full path

**Returns**: `Object`, java script object

### Player.macros(macrosJsonNameOrUrl) 

Import macros json file and extend it using @see LLElement

**Parameters**

**macrosJsonNameOrUrl**: `String`, json file name of full path

**Returns**: `LLMacros`, java script object with tranformed all lines to @see {@link LLElement}'s

### Player.stringToObject(string) 

Convert (evaluate) string to java script object

**Parameters**

**string**: `String`, script source

**Returns**: `Object`, java script object

### Player.getUrlParam(paramName, defaultValue) 

Return a parameter value from the target script URL parameters

**Parameters**

**paramName**: `String`, parameter name

**defaultValue**: `Object`, retunr default value if prameter not exists

**Returns**: `String`, return a parameter value from the current URL

### Player.makeFullUrl(fileNameOrUrl) 

For script or resource loading needs full path until script or resource.If given script or resource path is not in full then it will be changedaccording to root (target) script path.Example:---------------------------------------------------------------------------------- Root (target) script path: file://c:/path/to/Scripts/launchedScript.js---------------------------------------------------------------------------------- fileNameOrUrl                       | returns---------------------------------------------------------------------------------- file://c:/path/to/Scripts/script.js | file://c:/path/to/Scripts/script.js http://c:/path/to/Scripts/script.js | http://c:/path/to/Scripts/script.js ./script.js                         | rootScriptPath +/script.js ./../json/macros.json               | rootScriptPath + /json/macros.json /utils/utils.js                     | config.scriptsFolder + /utils/utils.js utils/utils.js                      | config.scriptsFolder + '/' + utils/utils.js /utils/utils.js?param=val           | config.scriptsFolder + '/' + utils/utils.js                                     |           and parameters saves to urlParams----------------------------------------------------------------------------------

**Parameters**

**fileNameOrUrl**: `String`, file name or path

**Returns**: `String`, full path to file



* * *










