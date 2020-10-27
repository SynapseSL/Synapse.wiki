# Events
If you want to execute your code when something happen you can hook a method to an Event.

In order to do this you need the use the EventHandler object which you can get with `SynapseController.Server.Events` or `Synapse.Api.Events.EventHandler.Get`

In this object are different types of Events:
* Server => All Events which has something to do with the Server
* Player => All Events which has something to do with a Player
* Round => All Events which has something to do with the Round
* Map => All Events which has something to do with the Map
* Scp => All Events which has something to do with the Scp's.

Example:
```csharp
using Synapse.Api;
using Synapse.Api.Plugin;

namespace FirstPlugin
{
    [PluginInformation(
        Name = "FirstPlugin", //The Name of Your Plugin
        Author = "Dimenzio", // Your Name
        Description = "My First Awesome Plugin", // A Description for your Plugin
        LoadPriority = int.MinValue, //When your Plugin should get loaded (use int.MinValue if you don't know how to use it)
        SynapseMajor = 2, //The Synapse Version for which this Plugin was created for (SynapseMajor.SynapseMinor.SynapsePatch => 2.0.0)
        SynapseMinor = 0,
        SynapsePatch = 0,
        Version = "v.1.0.0" //The Current Version of your Plugin
        )]
    public class PluginClass : AbstractPlugin
    {
        public override void Load()
        {
            Logger.Get.Info("Hello World");
            SynapseController.Server.Events.Player.PlayerJoinEvent += OnJoin;
        }

        //This Method is completely Optional and don't need to be even in the code but it is called when Synapse reloads all Configs
        public override void ReloadConfigs()
        {
        }

        public void OnJoin(Synapse.Api.Events.SynapseEventArguments.PlayerJoinEventArgs ev)
        {
            ev.Player.SendBroadcast(5,"Welcome Player to my Server");
        }
    }
}
```

Next-Step is to look into the [Config and Translation system](https://github.com/SynapseSL/Synapse/wiki/Configs).