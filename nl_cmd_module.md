# Documentation (nl_cmd_module)

### Author: NeverLost
### Version: 1.0.3
This script contains the official API functions of nl_cmd. To call them, the mod author simply needs to extend the base nl_cmd_module script,
and then register/unregister commands in the manner that suits them best. For example, in the OnInit() script event.

## Overview
### Properties
* [CMD_QUEST_FORM](#CMD_QUEST_FORM)
* [AdvancedFeatures](#AdvancedFeatures)

### Functions
* [RegisterCommand](#RegisterCommand)
* [UnregisterCommand](#UnregisterCommand)
* [PrintConsole](#PrintConsole)
* [ClearConsole](#ClearConsole)
* [ExecuteConsoleNative](#ExecuteConsoleNative)
* [GetCurrentConsoleSelection](#GetCurrentConsoleSelection)
* [SetCurrentConsoleSelection](#SetCurrentConsoleSelection)
* [GetLastConsoleCommand](#GetLastConsoleCommand)

## Properties
#### <a id="CMD_QUEST_FORM"></a> `int property CMD_QUEST_FORM = 0x00000D61 autoreadonly`
 The core nl_cmd quest script form 
***
#### <a id="AdvancedFeatures"></a> `bool property AdvancedFeatures hidden`
Toggles the advanced features flag on the script. If enabled, two commands will automatically be registered for use in-game: \
RegisterCommandOn_thisscriptname(string,string,string,string) \
UnregisterCommandFrom_thisscriptname(string)


**Get:**
If AdvancedFeatures is enabled or not. Default is False.

**Set:**
bool - Enable AdvancedFeatures
***

## Functions
#### <a id="RegisterCommand"></a> `bool function RegisterCommand(string cmd, string callback, string vars = "", string desc = "")`
Register a new command to the nl_cmd framework.

**Params:**
* cmd - The command string. All characters are allowed except '(' and ')'
* callback - The string name of the event callback function
* vars - A variable type definition represented as a string if the callback takes any arguments. Types are separated by , and no spaces, e.g. "string,string,int" or "bool". Valid types are bool, int, string, form, float
* desc- A string description of the command that will be printed to the console if the player types "nl_cmd help commands"

**Return:**
A bool indicating if the registration succeeded or not
***
#### <a id="UnregisterCommand"></a> `bool function UnregisterCommand(string cmd)`
Unregister an existing command from the nl_cmd framework.

**Params:**
* cmd - The command string

**Return:**
A bool indicating if the unregistration succeeded or not
***
#### <a id="PrintConsole"></a> `function PrintConsole(string text)`
Print some text to the console.

**Params:**
* text - The text string to print to the console
***
#### <a id="ClearConsole"></a> `function ClearConsole()`
Clear the console history.
***
#### <a id="ExecuteConsoleNative"></a> `function ExecuteConsoleNative(string cmd)`
Execute a native console command.

**Params:**
* cmd - The native string command to execute
***
#### <a id="GetCurrentConsoleSelection"></a> `objectreference function GetCurrentConsoleSelection()`
Get the current user reference selection in the console menu. \
This is only a wrapper around the SKSE Game.GetcurrentConsoleRef().

**Return:**
The object reference of the currently selected object, or None if nothing is selected
***
#### <a id="SetCurrentConsoleSelection"></a> `function SetCurrentConsoleSelection(objectreference obj)`
Set the current user reference selection in the console menu.

**Params:**
* obj - The object reference to set the selection to
***
#### <a id="GetLastConsoleCommand"></a> `string function GetLastConsoleCommand()`
Get the last command that the user input into the console.

**Return:**
The command string
***
