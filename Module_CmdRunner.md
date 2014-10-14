# Command runner

***

## Module purpose:



## Example usage:

Using the Cmdrunner with the implicit output handler (NullOutputHandler) and wait for the process to finish. In this example, the process "echo" is called with the argument "test".
`CmdRunner runner = new CmdRunner("echo", "test");`
`runner.Run(true);`

Using the Cmdrunner with an explicit output handler (ListStringOutputHandler) and wait for the process to finish. In this example, the process "echo" is called with the argument "test".
`ListStringOutputHandler handler = new ListStringOutputHandler();`
`CmdRunner runner = new CmdRunner("echo", "test", handler);`
`runner.Run(true);`
`List<string> output = (List<string>)runner.outputHandler.GetOutput();`