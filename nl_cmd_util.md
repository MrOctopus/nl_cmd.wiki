# Documentation (nl_cmd_util)

### Author: NeverLost
### Version: 1.0.2
This script contains miscellaneous useful global functions.

## Overview
### Functions
* [GetModName](#GetModName)
* [GetScriptName](#GetScriptName)
* [HexStringToInt](#HexStringToInt)

## Functions
#### <a id="GetModName"></a> `string function GetModName(form to_find) global`
Get the mod name of a form.

**Params:**
* to_find - The form to find the mod name of

**Return:**
The mod name string
***
#### <a id="GetScriptName"></a> `string function GetScriptName(form to_find) global`
Get the script name form.

**Params:**
* to_find - The form to find the scripts name of

**Return:**
The script name string
***
#### <a id="HexStringToInt"></a> `int function HexStringToInt(string hex_string) global`
Converts a given hex string to an int.

**Params:**
* hex_string - The hex string to convert (0x prefix is optional)

**Return:**
The int conversion
***
