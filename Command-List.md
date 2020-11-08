# Synapse Commands
There are 3 Different Types of Commands:
1. GameConsole: These can only be used by the ServerConsole
2. RemoteAdmin: These can only be used by the Remote Admin (you can use `/` in the Client/ServerConsole to access the Remote Admin from there)
3. Client: These can only be used by the ClientConsole (you can access them from the Server Console with a `.`)

| Command | Permissions | Aliases | Command Type | Description |
| :-: | :-: | :-: | :-: | :-: |
| help | synapse.command.help | h | ClientConsole,RemoteAdmin,ServerConsole | Gives you a list of all Commands which you can execute int the same Console Type |
| plugin | synapse.command.plugins | pl, plugins | ClientConsole, RemoteAdmin, ServerConsole | Gives you a List of all Plugins |
| reload | synapse.command.reload | rl | ServerConsole, RemoteAdmin | Reloads everythin in Synapse(Permissions,Configs, etc.) |
| giveitem | synapse.command.give | gi | RemoteAdmin,ServerConsole | Gives a Player an Item (you can define also size and give custom items with it) |
| setclass | synapse.command.setclass | sc,class | RemoteAdmin,ServerConsole | Sets the Role of a Player (you can also set CustomRoles with id) |
| mappoint | synapse.command.mappoint | getmappoint,mp | RemoteAdmin | Gives you the position you are looking at as MapPoint (useful for configs) |
| permission | none | pm | RemoteAdmin,ServerConsole | A Command for Permissions. `permission me` needs no permisiion permission `permission groups` needs `synapse.permission.group`|
| keypress | none | key | ClientConsole | A Command for a special Synapse Feature. Read [here](https://github.com/SynapseSL/Synapse/wiki/KeyBind-System) more about it |
