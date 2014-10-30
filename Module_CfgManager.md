# Configuration Manager

***

## Module purpose:

This module allows the user to easily add a configuration/preference system to their application using various handler type. The interface used for this is the IConfigSystem. Currently, a few configuration systems are bundled but it's possible for the user to implement their own.


## Example usage:

Using the CfgManager with the default ConfigSystem (NullConfigSystem). Note that the NullConfigSystem is an implementation that will not save nor reload anything.

`string filePath = System.IO.Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "file.cfg");`<br>
`CfgManager mgr = new CfgManager(filePath , TypeOf(NullConfigSystem));`<br>
`mgr.ReadConfig();`

Using the CfgManager with the XmlConfigSystem implementation. 

`string filePath = System.IO.Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "file.cfg");`<br>
`CfgManager mgr = new CfgManager(filePath , TypeOf(XmlConfigSystem));`<br>
`mgr.ReadConfig();`

In order to access the read value, simply call the method GetValue.

`string value = mgr.GetValue("myVariable");`

In the same scope of idea, one can set a variable value using the SetValue method. Note that this will overwrite the variable value if there was something previously set.

`mgr.SetValue("myVariable", "myValue");`

Also, it's possible to remove the value for a variable with the method RemoveVariable.

`mgr.RemoveVariable("myVariable");`

In order to write the content of the dictionary, just use the WriteConfig method. Note that a previously ConfigSystem must be selected before using this method.

`string filePath = System.IO.Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "file.cfg");`<br>
`CfgManager mgr = new CfgManager(filePath , TypeOf(XmlConfigSystem));`<br>
`// Insert your SetValue here`<br>
`mgr.WriteConfig();`

### Currently available ConfigSystem(s):
* NullConfigSystem (Default, does nothing)
* TxtConfigSystem (Simple var=val structure, one per line)
* IniConfigSystem (Supports of headers, see special notes)
* XmlConfigSystem (Structure of choice, evolve-able with versioning model, bound to be enhanced in the future. Likely to support other type of value sooner than the other systems)

## Special Notes:
* It's possible to pass the type or an actual instance of the config system. Passing the type will simply create a new instance of it.
* The system currently uses a <string, string> dictionary so all the input and output has to be done in string. This is bound to change in the future.
* The IniConfigSystem Variable syntax must be formatted like this:  "Header_Variable". If no header is provided, the system will assume "Generic" as the header name.
