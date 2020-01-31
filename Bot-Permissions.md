In addition to the normal Discord permissions, OldWolv also adds 5 new permission "groups". Most commands will determine if a user can do something based off of their group(s), rather then Discord's permissions e.g. `verify` only requires *Server Staff*, so that people without Manage Roles can verify people.

2 of them (Bot Owner / Staff) apply everywhere, while the other 3 only apply in a server.

You can check what groups a user has in the current guild with the [Lookup module](https://github.com/underscore11code/oldwolv/wiki/Lookup-Module)'s `lookup user` command (badges shown at the top).
# Server Staff
Automatically given if the user has any of the following permissions: Administrator, Manage Server, Manage Roles, Manage Members, Manage Channels, Ban Members, Kick Members.

*Server Admins* can also manually add roles to be marked as *Server Staff* with the [Config module](https://github.com/underscore11code/oldwolv/wiki/Config-Module)'s `addstaff <role>` command.
# Server Admin
Given if the user has the Administrator permission.
# Server Owner
Given if the user is the owner of the server
# Bot Staff
Currently just for future-proofing, if I ever get any bot support staff, they'll receive this likely.
# Bot Owner
Given to the owner of the bot (_11)