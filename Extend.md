# Global





* * *

## Class: LLMacros
Extends each property loaded from json file


## Class: LLElement
LazyLinks Element class

### LLElement.value(value(s)) 

Enter value to field.Join given arguments to one string and append it to macro line endPlay appended macro line, which sets value(s) to field

**Parameters**

**value(s)**: `value`, will be joined to one string                           and appended to macroline end

**Returns**: `Object`, Extended macros object

### LLElement.selectByIndex(value(s)) 

Select value(s) by index.Join given arguments per '#' symbol to one string and append it to macro line endPlay appended macro line, which selects value(s) on UI field

**Parameters**

**value(s)**: `String`, will be joined to one string                           and appended to macroline end

**Returns**: `Object`, Extended macros object

### LLElement.selectByIndexOrLast(index) 

Select value by index or select last option if given index > available options

**Parameters**

**index**: `Number`, option index of list-box or drop-down

**Returns**: `Object`, Extended macros object

### LLElement.selectByCode(value(s)) 

Select value(s) by code.Join given arguments per '%' symbol to one string and append it to macro line endPlay appended macro line, which selects value(s) on UI field

**Parameters**

**value(s)**: `String`, will be joined to one string                            and appended to macroline end

**Returns**: `Object`, Extended macros object

### LLElement.selectByText(value(s)) 

Select value(s) by text.Join given arguments per '$' symbol to one string and append it to macro line end

**Parameters**

**value(s)**: `String`, will be joined to one string                            and appended to macroline end

**Returns**: `Object`, Extended macros object

### LLElement.getSelectedIndex() 

Get selected index from drop-down or listbox

**Returns**: `Number`, selected index

### LLElement.getSelectedCode() 

Get selected code from drop-down or listbox

**Returns**: `String`, selected value text

### LLElement.getSelectedText() 

Get selected value from drop-down or listbox

**Returns**: `String`, selected value text

### LLElement.click(index) 

Click on element.

**Parameters**

**index**: `Number`, index of row/link/button on table

**Returns**: `Object`, Extended macros object

### LLElement.saveToVar(variable) 

Saves value to given variable nameNote:	Play engine playing macros lines separately, one by one that is reason why macros commands: SET and EXTRACT not works. To solve that problem please use functions: 'saveToVar' and 'valueFromVar'

**Parameters**

**variable**: `varName`, name

**Returns**: `Object`, Extended macros object

### LLElement.valueFromVar() 

Replace variable name to value on macroline

**Returns**: `Object`, Extended macros object

### LLElement.getMacro() 

Get iMacro line

**Returns**: `String`, iMacros line

### LLElement.getId() 

Get element id

**Returns**: `String`, element id

### LLElement.exists() 

Check is it exists

**Returns**: `Boolean`, true if exists, otherwise false

### LLElement.getElement() 

Get HTML Element

**Returns**: `HTMLElement`, HTMLElement

### LLElement.joinArguments(arguments, separator) 

Recursively concatenating a javascript function arguments

**Parameters**

**arguments**: `Array`, function arguments

**separator**: `String`, separator between arguments

**Returns**: `String`, concatenated arguments

### LLElement.getApplicableIndex(element, index) 

Checks has given index is not out of range

**Parameters**

**element**: `HTMLElement`, HTML Element

**index**: `Number`, drop-down or list-box index

**Returns**: `Number`, return given index if it is applicable



* * *










