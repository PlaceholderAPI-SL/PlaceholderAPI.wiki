This page is about using PlaceholderAPI in your own plugin, to either let other plugins use your plugin, or just use placeholders from other plugins in your own.!

## First steps
Before you can actually make use of PlaceholderAPI, you first have to import it into your project.

## Adding placeholders to PlaceholderAPI

A full guide on how to create expansions can be found on the [[PlaceholderExpansion]] page of this wiki.

## Setting placeholders in your plugin
PlaceholderAPI offers the ability, to automatically parse placeholders from other plugins within your own plugin, giving the ability for your plugin to support thousands of other placeholders without depending on each plugin individually.  
To use placeholders from other plugins in our own plugin, we simply have to use the `SetPlaceholders` method.

It is also important to point out, that any required plugin/dependency for an expansion has to be on the server and enabled, or the `setPlaceholders` method will just return the placeholder itself (do nothing).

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