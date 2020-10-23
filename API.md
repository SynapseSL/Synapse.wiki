# SynapseController
The SynapseController is the main Object which contains almost the entire Synapse Api.

It Contains 3 static Objects:
* [Server]()
* [PluginLoader]()
* [CommandHandlers]()

# Server
Namespace: Synapse

This Object contains the API to interact with many Features of Scp:SL.

You can get it with `SynapseController.Server` or with `Server.Get`(the second is the same so it is just a shortcut)

The Fileds it contains
* [Logger]()
* [Map]()
* [Files]()
* [Events](https://github.com/SynapseSL/Synapse/wiki/Events)
* [RoleManager](https://github.com/SynapseSL/Synapse/wiki/CustomRoles)
* [ItemManager](https://github.com/SynapseSL/Synapse/wiki/Items)
* [Configs]()
* [PermissionHandler]()
* Host => The Player Object of the Server
* Port => The Port the Server is running on
* Name => The ServerName
* FF => FriendlyFire
* Players => Gives you a List of all Players on the Server
* ServerConsole => Gives you the Server Console Object (Vanilla Objects not recommended to use)
* GameConsole => Gives you the Game Console Object (Vanilla Objects not recommended to use)

The Methods it contains
* Reload() => Reloads all Synapse Features
* GetObjectsOf<TObject>() => Gives you all Unity Objects of that type
* GetObjectOf<TObject>() => Gives you the first Object of that type the Server can find
* GetPlayers(Func<Player,bool> func) => Gives you a list of Players with special requirements(Example: GetPlayers(x => x.NickName == "Dimenzio") => Gives you all Players which name is Dimenzio)
* GetPlayer(string) => Gives you the Player with that userid/playerid/nickname
* GetPlayer(int playerid) => Gives you the Player with that playerid

# Logger
Namespace: Synapse.Api

This Object contains Methods to send Messages in the Server Console

You can get it with `SynapseController.Server.Logger` or with `Logger.Get`(the second is the same so it is just a shortcut)

* Info(string) => Sends an Information in the Console
* Warn(string) => Sends an Warn in the Console
* Error(string) => Sends an Error in the Console
* Send(string,ConsoleColor) => Sends a Message with a defined color in the Console (Plugin name will not be added).

# Map
Namespace: Synapse.Api

You can get it with `SynapseController.Server.Map` or `Map.Get`(the second is the same so it is just a shortcut)

This Object contains the fields:
* [Nuke]()
* [Round]()
* [Decontamination]()
* [Scp914]()
* Teslas => A List of all [Tesla]() objects on the Server
* Elevators => A List of all [Elevator]() objects on the Server
* Doors => A List of all [Door]() objects on the Server
* Rooms => A List of all [Room]() objects on the Server
* Generators => A List of all [Generator]() objects on the Server
* WorkStations  => A List of all [WorkStation]() objects on the Server
* Ragdolls => A List of all [Ragdoll]() objects on the Server
* Items => A List of all [SynapseItem](https://github.com/SynapseSL/Synapse/wiki/Items) objects on the Server.
* IntercomText => The text which will be displayed in the intercom
* Seed => The current Map Seed

This Methods contains it:
* CreateDummy() => Creates a [Dummy]() object
* CreateWorkStation() => Creates a [Workstation]() object
* SendBroadcast() => Sends to all Players a Broadcast

# Nuke

# NukeInsidePanel

# NukeOutsidePanel

# Round

# Decontamination

# Scp914

# Tesla

# Elevator

# Door

# Room

# Generator

# WorkStation

# Ragdoll

# Dummy

# FileLocations

# ConfigHandler

# PermissionHandler
