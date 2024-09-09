Here are frequently asked questions about stuff related to PlaceholderAPI.

## What is an Expansion?
An expansion (aka PlaceholderExpansion) usualy refers to a separate dll file that is added to PlaceholderAPI's `expansion` folder to add extra placeholders to use in other plugins.  
External PlaceholderExpansions are downloaded from PlaceholderAPI's eCloud through the [[`/papi ecloud download <expansion>`|Commands#papi-ecloud-download]] command.

Some plugins may provide their PlaceholderExpansion directly without any external dll file being used.

## It only shows `NaN` and not the variable
When a plugin or `/papi parse me %placeholder%` only returns the placeholder itself and no value should you check for the following things:

- ### The expansion is actually installed.
  In many cases is the cause that the expansion of the placeholder is missing.  
  Just execute `/papi ecloud <name of expansion>`. You can find a list of Expansions and their Placeholders [[on this page|Placeholders]].

- ### Plugin actually supports PlaceholderAPI
  It can happen that the plugin you use to display the placeholder in doesn't support PlaceholderAPI. In such a case check, if the parse command returns the actual value of a placeholder.  
  If that is the case while the plugin is still displaying the placeholder, can this be an indicator of the plugin not supporting PlaceholderAPI.

  You can find a list of plugins supporting PlaceholderAPI [[here|Plugins-using-PlaceholderAPI]].  
  Just make sure that "Supports placeholders" has a check mark in front of it.

- ### No typo in the placeholder
  Double-check that the placeholder you set doesn't contain a typo.

- ### Plugin is enabled
  If an expansion depends on a plugin, make sure you have the plugin installed and that it is enabled.

## I can't download the expansion
Make sure, that the connection to the website isn't blocked by a firewall or similar.  
Next step would be to check if the expansion actually exists on the cloud. Not all plugins provide their placeholders through a separate jar on the cloud. Some have them build in and register them on startup.


If both checks failed, go to the cloud-page and download the dll manually. Put it then in the `expansions` folder of PlaceholderAPI (`.config/EXILED/plugins/Expansions`).  

## How can other plugins use my placeholders with PlaceholderAPI?
A tutorial can be found [[here|Hook into PlaceholderAPI]]!

## Can I help on this wiki?
You sure can!  
We welcome contributions to our wiki by everyone. If you found a typo or want to improve this wiki in another way, head over to the [Wiki's readme file][readme] to find out about how you can contribute towards this wiki.

## Is this an original Project?
No, this is not the original project, this a port of the original project to SCP:SL to see the original project, check them out on [SpigotMC](https://www.spigotmc.org/resources/placeholderapi.6245/), Assets and wiki style are from them this is a port and everything is ported to be a perfect replica