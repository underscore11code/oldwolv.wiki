The Config module has commands for getting and setting config options.
# Commands
`addstaff <role ID|role mention>`, `remstaff <roleID|role mention` Adds/removes a role as *Server Staff*. Requires *Server Admin*.

`staff` Lists all *Server Staff* roles, both manually and automatically recognized.

`disable <command>`, `enable <command>` Disables or enables a command in the server. *Server Admins* override this check.

`disabled` Lists all disabled commands.

`setverifiedrole <role ID|role mention>` Sets the role to be given upon verification.