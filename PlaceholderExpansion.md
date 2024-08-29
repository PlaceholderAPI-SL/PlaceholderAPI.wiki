## Overview
This page will cover how you can create your own [`PlaceholderExpansion`][placeholderexpansion] which you can either [[Upload to the eCloud|Expansion cloud]] or integrate into your own plugin.

It's worth noting that PlaceholderAPI relies on expansions being installed. PlaceholderAPI only acts as the core replacing utility while the expansions allow other plugins to use any installed placeholder in their own messages.
You can download Expansions either directly from the eCloud yourself, or download them through the [[download command of PlaceholderAPI|Commands#papi-ecloud-download]].

## Table of Contents

- [Getting started](#getting-started)
  - [Common Parts](#common-parts)
- [Without a Plugin](#without-a-plugin)
- [With a Plugin (External Jar)](#with-a-plugin-external-jar)
- [With a Plugin (Internal Class)](#with-a-plugin-internal-class)
  - [Register the Expansion](#register-the-expansion)

## Getting started
For starters, you need to decide what type of PlaceholderExpansion you want to create. There are various ways to create an expansion. This page will cover the most common ones.

### Common Parts
All shown examples will share the same common parts that belong to the PlaceholderExpansion class.  
In order to not repeat the same basic info for each method throughout this page, and to greatly reduce its overall length, we will cover the most basic/necessary ones here.


#### Basic PlaceholderExpansion Structure
```c#
    public class ExampleExpansion : PlaceholderExpansion
    {
        public override string Author { get; set; } = "NotZer0Two";
        public override string Identifier { get; set; } = "example";
        public override string RequiredPlugin { get; set; } = null;
    }
```
Let's quickly break down the different methods you have to implement.
- #### Author
  This method allows you to set the name of the expansion's author.
- #### Identifier
  The identifier is the part in the placeholder that is between the first `%` (Or `{` if bracket placeholders are used) and the first `_`.\n
  Because of that can you not use `%`, `{`, `}` or `_` in your identifier.
- #### RequiredPlugin
  This is a string, which means the plugin that is needed for it to load. (Set it to null if you are using it inside your Plugin)

Those are all the neccessary parts for your PlaceholderExpansion.  
Any other methods that are part of the PlaceholderExpansion class are optional and will usually not be used, or will default to a specific value. Please read the comments of those methods for more information.

You must choose between one of these two methods for handling the actual parsing of placeholders:

- #### OnRequest(Player, String)
  If not set, this method will try `OnOfflineRequest`.
  With this you can return null which PlaceholderAPI will see with `NaN`
- #### OnOfflineRequest(String)
  If not set, this method will try `OnRequest`.
  This method is recommended as it allows the usage of no players, meaning that you can get any information (i.e. server).
----
## Without a Plugin
An expansion does not always need a plugin to rely on. If the placeholders it provides can return values from just the server itself or some other source (i.e. C# itself), then it can work independently.

These kinds of expansions don't require any additional plugins to function.  
When creating such an expansion is it recommended to use OnOfflineRequest(String).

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
If your expansion relies on a plugin to provide its placeholder values, you will need to override a few more methods to make sure everything will work correctly.

It is worth noting that it is a bit more difficult to make a separate dll file that depends on a plugin, as it will require the plugin to have some sort of accessible API in order to get the required values.

----
## With a Plugin (Internal Class)
The way expansions are handled when they are part of the plugin itself is fairly similar to when you [make an expansion without a plugin dependency](#without-a-plugin).

In fact, you don't even have to override the `RequiredPlugin` and `CanRegister` methods as it is always guaranteed that the plugin is available.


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
To register the expansion, you will need to call the `register()` method yourself.
This should be done in your plugin's `onEnable()` method after you make sure that PlaceholderAPI is installed and enabled.