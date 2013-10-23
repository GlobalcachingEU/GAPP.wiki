When the application starts, an object is created (Engine) that implements Framework.Interfaces.ICore. This object is referred to as Core.

Core acts as a data container and events are triggered on changes. This page will list the most important properties, methods and events of Core.

### Plugins
        List<IPlugin> GetPlugin(PluginType pluginType);

This method returns all available plugins of a specific type.

        List<IPlugin> GetPlugins();

This method return a list of all available plugins

        string PluginDataPath { get; set; }

This property returns the current/active settings folder.

### Data containers
        Framework.Data.GeocacheCollection Geocaches { get; }
        Framework.Data.WaypointCollection Waypoints { get; }
        Framework.Data.LogCollection Logs { get; }
        Framework.Data.LogImageCollection LogImages { get; }
        Framework.Data.GeocacheImageCollection GeocacheImages { get; }
        Framework.Data.UserWaypointCollection UserWaypoints { get; }
        Framework.Data.GeocacheAttributeCollection GeocacheAttributes { get; }
        Framework.Data.GeocacheTypeCollection GeocacheTypes { get; }
        Framework.Data.GeocacheContainerCollection GeocacheContainers { get; }
        Framework.Data.LogTypeCollection LogTypes { get; }
        Framework.Data.WaypointTypeCollection WaypointTypes { get; }

