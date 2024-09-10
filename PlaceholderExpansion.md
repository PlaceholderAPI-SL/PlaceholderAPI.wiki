## Overview
This page will guide you on how to create your own `PlaceholderExpansion`, which you can either [[Upload to the eCloud|Expansion cloud]] or integrate into your own plugin.

It's important to note that PlaceholderAPI depends on expansions being installed. PlaceholderAPI itself is the core utility, while expansions provide the actual placeholders that other plugins can use in their messages.
You can download expansions either directly from the eCloud or by using the [[download command of PlaceholderAPI|Commands#papi-ecloud-download]].

## Table of Contents

- [Getting started](#getting-started)
  - [Common Parts](#common-parts)
- [Without a Plugin](#without-a-plugin)
- [With a Plugin (External Jar)](#with-a-plugin-external-jar)
- [With a Plugin (Internal Class)](#with-a-plugin-internal-class)
  - [Register the Expansion](#register-the-expansion)

## Getting started
To start, you need to decide what type of `PlaceholderExpansion` you want to create. There are several methods for creating an expansion, and this page will cover the most common approaches.

### Common Parts
All examples will include the common elements of the PlaceholderExpansion class. To avoid repeating the same basic information for each method and to keep the page concise, we'll cover the essential details here.

#### Basic PlaceholderExpansion Structure
```c#
    public class ExampleExpansion : PlaceholderExpansion
    {
        public override string Author { get; set; } = "NotZer0Two";
        public override string Identifier { get; set; } = "example";
        public override string RequiredPlugin { get; set; } = null; // or "MyPluginName"
    }
```
Let's quickly break down the different methods you need to implement:
- #### Author
  This method sets the name of the expansion's author.
- #### Identifier
  The identifier is the part of the placeholder between the first `%` (or `{` if using bracket placeholders) and the first `_`. Therefore, `%`, `{`, `}`, or `_` cannot  be used in your identifier.
- #### RequiredPlugin
  This is a string that specifies the plugin required for the expansion to load. Set it to `null` if the expansion is integrated directly into your own plugin or doesn't require any plugins.

These are the essential parts of your PlaceholderExpansion. Any additional methods in the PlaceholderExpansion class are optional and typically not required, or they will default to specific values. Be sure to check the comments of those methods for more details.

You need to choose between the following two methods for handling the actual parsing of placeholders:

- #### OnRequest(Player, String)
  If this method is not set, PlaceholderAPI will attempt to use `OnOfflineRequest` instead. This method allows you to return `null`, which PlaceholderAPI   will interpret as `NaN`.
- #### OnOfflineRequest(String)
  If this method is not set, PlaceholderAPI will try `OnRequest`. This method is recommended because it does not require a player context, allowing you to retrieve any information (e.g., server data).
----
## Without a Plugin
An expansion doesn't always need to rely on a plugin. If the placeholders it provides can return values from just the server itself or another source (e.g., C# itself), it can operate independently.

For such expansions, it's recommended to use OnOfflineRequest(String).

#### Full Example
Please see the [Common parts](#common-parts) section for info on the other methods.

```c#
    public class ExampleExpansion : PlaceholderExpansion
    {
        public override string Author { get; set; } = "NotZer0Two";
        public override string Identifier { get; set; } = "example";
        public override string RequiredPlugin { get; set; } = null;

        public override string OnOfflineRequest(string param)
        {
            if(param == "placeholder1")
            {
                return "Placeholder Text 1";
            }

            if(param == "placeholder2")
            {
                return "Placeholder Text 2";
            }

            return null; // Placeholder is unknown by the Expansion
        }
    }
```

----
## With a Plugin (External DLL)
If your expansion depends on a plugin to provide placeholder values, you'll need to override a few additional methods to ensure proper functionality.

Keep in mind that creating a separate `.dll` file that relies on another plugin can be more challenging, as it requires the plugin to have an accessible API to fetch the necessary values.

----
## With a Plugin (Internal Class)
When expansions are part of the plugin itself, handling them is quite similar to creating an expansion without a plugin dependency.

In this case, you don't need to override the `RequiredPlugin` or `CanRegister` methods, as it's guaranteed that the plugin is always available.


#### Full Example
Please see the [Common parts](#common-parts) section for info on the other methods.

```c#
    public class ExampleExpansion : PlaceholderExpansion
    {
        public override string Author { get; set; } = "NotZer0Two";
        public override string Identifier { get; set; } = "example";
        public override string RequiredPlugin { get; set; } = null;

        public override string OnOfflineRequest(string param)
        {
            if(param == "placeholder1")
            {
                return Plugin.Instance.Config.Text;
            }

            if(param == "placeholder2")
            {
                return "Placeholder Text 2";
            }

            return null; // Placeholder is unknown by the Expansion
        }
    }
```

### Register the Expansion (Optional)
To register the expansion, you can call the `register()` method yourself. This should be done in your plugin's `onEnable()` method, after confirming that PlaceholderAPI is installed and enabled.