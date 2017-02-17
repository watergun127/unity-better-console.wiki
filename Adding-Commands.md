First, make sure the script that registers the command has a `using TurboTurnip.BetterConsole;` directive. This exposes the BetterConsole API to the script in question. 

Next, create a `void RegisterCommands()` function in your script. This function will be called on scene load in any scene containing a BetterConsoleGUI. This is where commands should be registered. 

To register a command, use the function `BetterConsole.RegisterCommand(string name,ConsoleCommandCallback callback,string explanation,params ConsoleArgument[] args)`. In order, the arguments are:

`name`: The name of the command. You can't have two commands with the same name.  
`callback`: A delegate to call when executing the command. Should be of type `bool foo(List<Object> args)`, returning true if the command was sucessful.  
`explanation`: A short description of the command. Used when calling 'help <name>'.  
`args`: The arguments used by this command. 

e.g. `BetterConsole.RegisterCommand("translate",TranslateCommand,"Translates to_move by move_delta",new ConsoleArgument(typeof(Transform),"to_move"),new ConsoleArgument(typeof(Vector3),"move_delta"));`

Now your command can be called by typing its name into the console with arguments.