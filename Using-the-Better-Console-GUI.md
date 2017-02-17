# Adding the GUI to a scene
To add the Better Console GUI to a scene, simply create a GameObject and add a BetterConsoleGUI script by clicking Add Component and searching for BetterConsoleGUI. 
This script has two options: 
- Show Console [bool], which decides whether the console is shown by default, or has to be toggled first.
- Console Key [KeyCode], which is the key that toggles the Better Console GUI.

# Changing how the GUI is toggled
In the Source engine, which this console is inspired by, the developer console must be activated in the settings menu, and the key for toggling it can be rebound. BetterConsoleGUI doesn't support this by default, and so must be modified. You can do this by either:

### Changing the BetterConsoleGUI script
Go into the script and change the ShouldToggle function to whatever you want.

### Overriding the BetterConsoleGUI class
Add a new C# script to your project named something like "MyConsoleGUI" or "<Game Name Here>ConsoleGUI".
Open the script, and replace the line
`class MyConsoleGUI : MonoBehaviour{` with `class MyConsoleGUI : BetterConsoleGUI{`.

Remove the functions from the class and add a new function `public override bool ShouldToggle()` and make it return true if you want to toggle the GUI.