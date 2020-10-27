# Config.syml
The `config.syml` is the main Config for all Plugins which you can easily use in your Plugin.

First of all create a Class which inherit from `AbstractConfigSection` or `IConfigSection` and add all fields in it which you need for your Config.
Then if you want to explain the Config in the `config.syml` add the attribute Description to the fields.

Example:
```csharp
using Synapse.Config

namespace FirstPlugin
{
    public class MyPluginConfiguration : AbstractConfigSection
    {
        [Description("How long the Broadcast should be shown")]
        public ushort broadcasTime = 5;
    }
}
```

After this add a field to your PluginClass with this class and give it the Attribute `Synapse.Api.Plugin.Config` (optionally you can give the Section a name by adding section = "MySectionName")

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
        [Synapse.Api.Config(section = "FirstPlugin")]
        public static MyPluginConfiguration Config; //It doesn't have to be static but it made it easier to access

        public override void Load()
        {
            Logger.Get.Info("Hello World");
            SynapseController.Server.Events.Player.PlayerLeaveEvent += OnLeave;
        }

        //This Method is completely Optional and don't need to be even in the code but it is called when Synapse reloads all Configs
        public override void ReloadConfigs()
        {
        }

        public void OnLeave(Synapse.Api.Events.SynapseEventArguments.PlayerJoinEventArgs ev)
        {
            ev.Player.SendBroadcast(Config.broadcasTime,"A Player left the Server");
        }
    }
    
    public class MyPluginConfiguration : AbstractConfigSection
    {
        [Description("How long the Broadcast should be shown")]
        public ushort broadcasTime = 5;
    }
}
```

This Config field will be automatic be reloaded by Synapse so you don't have to worry needing to update this.
# Translation
Every Plugin can create a Translation file in which are all translation of the Plugin.

In Order to use it you have to create a `Dictionary<string,string>` and use `pluginClass.Translation.CreateTranslations(dictionary)`

After this you can get the Translation with `pluginClass.Translation.GetTranslation(key)`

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
        [Synapse.Api.Config(section = "FirstPlugin")]
        public static MyPluginConfiguration Config; //It doesn't have to be static but it made it easier to access

        public override void Load()
        {
            Logger.Get.Info("Hello World");
            SynapseController.Server.Events.Player.PlayerLeaveEvent += OnLeave;

            var trans = new Dictionary<string,string>
            {
                { "leavemessage" , "A Player left the Server" }
            };
            this.Translation.CreateTranslations(trans);
        }

        //This Method is completely Optional and don't need to be even in the code but it is called when Synapse reloads all Configs
        public override void ReloadConfigs()
        {
        }

        public void OnLeave(Synapse.Api.Events.SynapseEventArguments.PlayerJoinEventArgs ev)
        {
            ev.Player.SendBroadcast(Config.broadcasTime,this.Translation.GetTranslation("leavemessage"));
        }
    }
    
    public class MyPluginConfiguration : AbstractConfigSection
    {
        [Description("How long the Broadcast should be shown")]
        public ushort broadcasTime = 5;
    }
}
```

The Translation will be automatic be reloaded by Synapse so you don't have to worry needing to update this.

# Own Config Files and .syml files