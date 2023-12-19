## Details
The most essential thing is the plugin library (PrevLib). It contains most of the common methods that are used by other plugins, as well as creating a simple skeleton for them. The library gives access for easier settings menu creation, module handling, autoupdating and more as features will be added later.  
Plugin has file name `0PrevLib.plugin.js` so that it loads before everything else, ensuring that plugins which rely on the library work correctly.

## Plugin skeleton
A very basic plugin would look like this:
```js
/**
 * @name MyCoolPlugin
 * @description The best plugin around
 * @version 1.0.0
 * @author Prevter
 * @authorId 400199033915965441
 */

// Check if library exists
if (!global.PrevLib) throw new Error("PrevLib is required for this plugin to work.");

const config = {
    name: "TurboStream",
    description: "Stream in 1080p60 without Nitro",
    version: "1.0.0",
    changelog: `Added <b>cool</b> stuff`,
    // updateUrl: "https://prevter.github.com/bd-plugins/plugins/MyCoolPlugin.plugin.js"
}

module.exports = global.PrevLib.create(config, ([Plugin, Api]) => ({
    start() {
        // Run on startup
        Plugin.log("We're cool now 😎");
    },
    stop() {
        // Run on unload
        Plugin.log("We're not cool anymore 😔");
    }
}));
```

As you can see, we have to first check if the library is there (optional, but it allows to display a more detailed error message). Then we create a config, which contains all the same metadata you add at the top. You can also add `updateUrl` property, to run automated update checks by the library.  
After that, we can create our plugin instance, by calling a `create` method from the library, which takes the config we made earlier and a callback.  
In the callback, we have to define our plugin methods, most important of which are `start` and `stop`.  
`Plugin` can be used to access our plugin instance, while `Api` is used to access library methods.

## Plugin API
Here's a list of methods, which can be accessed through `Plugin` instance object:
- **log(...)**: Acts as `console.log()`, but adds a plugin name and version prefix for a prettier debug info.
- **save(key, value, plugin_name=null)**: Saves a `value` to the storage with given `key`. `plugin_name` argument allows to access other plugins saves, but is rarely used (mostly internally by the library).
- **saveSettings(settings=null, plugin_name=null)**: Shortcut for `save` method to save all settings from the plugin. First argument is used to combine the values of the settings with current ones (merge).
- **loadSettings(defaults={}, plugin_name=null)**: Same as `saveSettings` but instead loads from memory, setting defaults if necessary.

## Library API
These methods are marked as static and can be accessed through `Api` object.
- **libLog(...)**: Internal method for logging inside the library.
- **checkChangelog(config)**: Used to show a popup after a plugin update with it's changelog. Stores latest plugin version to show it only once.
- **getModules()**: Gets all the modules which are loaded by the Discord client.
- **findModule(filter)**: Looks for a certain module that has a specified method. `filter` is the name of the method.
- **getCurrentUser()**: Shortcut for `findModule("getCurrentUser").getCurrentUser()`
- **sendRequest(method, url, body, headers)**: Simple method for making HTTP requests
- **getPluginsDir()**: Returns the path to plugins directory, taking into account the operating system user runs.