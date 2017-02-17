The ConsoleArgument constructor takes a minimum of two arguments, the argument type and name. Optionally, you can pass in 2 bools that specify if the argument is optional or parametric i.e. you can pass in as many as you want.

`new ConsoleArgument(typeof(Vector3), "move_delta")` creates an argument of type Vector3 named "move_delta".  
`new ConsoleArgument(typeof(GameObject),"egger",true)` creates an optional argument, which may or may not be passed into the command function.  
`new ConsoleArgument(typeof(string),"to_echo",false,true)` creates a parametric argument of type string named "to_echo".  
This argument is used by the `echo` command, so you can type `echo hello world` and it will echo both `hello` and `world` seperately.