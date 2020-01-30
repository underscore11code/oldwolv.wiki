The Lookup Module has commands for looking up and listing various Discord Entities (channels, servers, users, invites, etc).
# Commands
`lookup <channel|server|user|invite|role> <entity ID|entity mention>` Looks up the given entity of the given type e.g. `$$lookup user @_11#8218` would give info about me.

`list <channels|roles>` Lists all of the given <type> in the server, respecting read/view permissions for listing channels. Also displays the ID of each.

# Planned Features
Automatically determining entity type if mentioned e.g. `$$lookup <@1234567890>` would look up user ID 1234567890, while <#0987654321> would look up channel ID 0987654321, etc.