## Initial Usage
When the application is started, a window will appear with a text box and a list box. To dismiss the application either press <kbd>ESC</kbd> or <kbd>ALT</kbd>+<kbd>,</kbd>. To restore a dismissed application back press <kbd>ALT</kbd>+<kbd>,</kbd> again. 

## Context
The application will pick up on the current context. If the user restores the application while e.g. doing something in Visual Studio, the commands that are bound to the 'devenv' context (context is the process name) will appear. 

## Create a command
There are different type of commands that the user can define:
* normal commands that are bound to some instruction (e.g. 'open')
* shortcuts
* auto handle windows 

### Normal commands
Normal commands are shown in .cmd folder under cmd_open.xml file.
* parameter: the path to the executable to start
* additional: additional cmd line arguments supplied
* cmd: the common name to which this command belongs
* type of command : (should be 1 or $(CMD_TYPE_OPEN_PROCESS))
* name: command display name

### Shortcuts
The shortcuts can be bound to a specific name of commands or based on context. 
* cmd: the common name to which this command belongs. Leave empty if you want this to be a context command
* name: command display name
* winctx: if this is a context command, the process name to which this command is bound (e.g. 'devenv' for Visual Studio)
* keys: SendKeys key combination (see https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.sendkeys?redirectedfrom=MSDN&view=netframework-4.8) Leave empty if no shortcut is required
* vsver: only important when working with Visual Studio ('15.0' for VS2017, '16.0' for VS2018)
* parameter: see 'Normal commands'
* additional: see 'Normal commands'

### Auto Handle Window
This type of commands is triggered automatically when any window on a system is created (provided that the title fits the filter)
* cmd: leave empty
* name: the title of the window to which the user want to apply the command
* keys: the key that the user want to send the command
