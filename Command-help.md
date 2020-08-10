Every new commands needs the messages for the help function. 

This is done in the decorator as follows: 

`@commands.command(name="command name", brief="command brief", usage="argument(s)", help="command help")`

with: 

* `command name`: the name of the command.   
  This is also the name that is used to call the command by the user. 
* `command brief`: the brief of the command.   
  This is the text that is displayed when the help for all commands or for 1 category is asked.   
  When this is not specified, command help will be used.   
  Add `**admin-only** \n\u2003` in front of the brief for commands that can only be used by admins.
* `argument(s)`: the list of arguments.   
  The optional arguments have to be placed between [] and the required arguments between <>.   
  The arguments have to be separated with \u2003
* `command help`: the long help text of the command. When a brief is specified, this is only printed when the help for the specific command is asked.  
 To include in the help are: an explanation similar to brief, what happens when an optional argument is not used and when it is used, an explanation of the arguments (same as in usage, [optional] <required>).   
  You can use \n to start a new line.   
  If you explain the arguments, add 2 newlines before and after the arguments and write: `[argument] \u2003 Explanation of the argument`.   
  Add `*admin-only* \u2003` in front of the help for commands that can only be used by admins.
