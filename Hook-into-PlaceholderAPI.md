This page explains how to use PlaceholderAPI in your plugin, either to allow other plugins to use placeholders from your plugin or to use placeholders from other plugins within your own!

## First steps
Before you can start using PlaceholderAPI, you need to import it into your project.

## Adding placeholders to PlaceholderAPI

A complete guide on how to create expansions is available on the [[PlaceholderExpansion]] page of this wiki.

## Setting placeholders in your plugin
PlaceholderAPI allows your plugin to automatically parse placeholders from other plugins, enabling support for thousands of placeholders without needing to rely on each plugin individually.
To use placeholders from other plugins in your plugin, simply use the `SetPlaceholders` method.

It's also important to note that any required plugin or dependency for an expansion must be present on the server and enabled. Otherwise, the Expansion will not be enabled.

**Example**:  
Let's assume we want to send an own join message that shows the group a player has.  
To achieve that, we can do the following:
```c#
    public class ExamplePlugin : Plugin<ExampleConfig>
    {

        public override void OnEnabled()
        {
            PlayerEvent.Join += OnJoin;

            base.OnEnabled();
        }

        public override void OnDisabled()
        {
            PlayerEvent.Join -= OnJoin;

            base.OnEnabled();
        }

        public void OnJoin(JoinedEventArgs ev)
        {
            String joinText = "%player_name% joined the server!";

            ev.Player.ShowHint(PlaceholderAPI.SetPlaceholders(ev.Player, joinText));
        }
    }
```