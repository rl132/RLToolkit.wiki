# Ini Parser

***

## Module purpose:

This module allows the user read and write INI files. There is several ways to initialize the module, either empty, with a file or with a list of strings.

## Example usage:

Fetching the info from an INI file in the local folder:

`IniParser reader = new IniParser("file.ini");`<br>

Fetching the info from an INI file in a specific folder:

`IniParser reader = new IniParser("file.ini", AppDomain.CurrentDomain.BaseDirectory);`<br>

Creating a completely blank INI file, which would allow to write it later on:

`IniParser reader = new IniParser();`<br>

Predefining a List<string> and filling it, then use this as input for the IniParser:

`List<string> input = new List<string>();`<br>
`input.Add("[header1]");`<br>
`input.Add("variable1=value");`<br>
`input.Add("variable2=value2");`<br>
`input.Add("[header2]");`<br>
`input.Add("variable3=foobar");`<br>
`IniParser handler = new IniParser(input);`<br>

Fetching a value from a reader already initialized:

`string value = reader.GetValue("header1", "variable2");`<br>

Adding a new entry to the IniParser:

`reader.AddDicEntry("Header1", "varX", "Sample Value");`<br>

## Special Notes:
* Fetching an invalid variable, will return an empty string.
* Supplying a full path as 'filename' will use this and ignore if a folder is supplied.
* It's advised to not use the Equal sign (=) in your value since it may interfere with the Var=Val patern of the Ini structure.
