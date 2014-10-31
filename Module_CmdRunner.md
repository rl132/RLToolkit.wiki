# Command runner

***

## Module purpose:

This module allows the user to easily call a command prompt with parameters, and the output can be fetched with the default OutputManager(s) provided or the user may implement their own. The OutputManager(s) all implement the interface IOutputManager, which allows the creation of custom handlers for your need. Both the output and error can be fetched through the interface.

## Example usage:

Using the Cmdrunner with the implicit output handler (NullOutputHandler) and wait for the process to finish. In this example, the process "echo" is called with the argument "test".

`CmdRunner runner = new CmdRunner("echo", "test");`<br>
`runner.Run(true);`

Using the Cmdrunner with an explicit output handler (ListStringOutputHandler) and wait for the process to finish. In this example, the process "echo" is called with the argument "test".

`ListStringOutputHandler handler = new ListStringOutputHandler();`<br>
`CmdRunner runner = new CmdRunner("echo", "test", handler);`<br>
`runner.Run(true);`<br>
`List<string> output = (List<string>)runner.outputHandler.GetOutput();`<br>