This page is for server owners or staff looking to learn how to use placeholders in a plugin.

If you're a developer interested in adding placeholder support to your own plugin or using placeholders from other plugins, check out [[Hook into PlaceholderAPI]].

## Prerequisites
Before using placeholders, make sure to check a few things first.

### Plugin supports PlaceholderAPI
The first and most important step is to confirm if the plugin you want to use placeholders with actually supports PlaceholderAPI.

One way to verify this is by visiting the [[website|https://papi-website.vercel.app/]].
If the plugin is listed there, it means PlaceholderAPI support is available.

If the plugin isn’t listed, you can usually check its plugin page, wiki, or other information sources to see if PlaceholderAPI is supported.

### Proper Internet connection
PlaceholderAPI connects towards an eCloud located under https://papi-website.vercel.app/ to retrieve information about placeholder expansions, but also to download said expansions from it.  
Make sure that your server is allowing external connections to the above URL. If it doesn't, and you're using a host, contact their support and ask them to whitelist this URL.

## Download/Get Expansion
PlaceholderAPI’s system allows placeholders to either be built directly into a plugin (if the placeholder relies on the plugin) or available separately as a downloadable .dll file from the PlaceholderAPI eCloud. Depending on which type you have, you may need to take additional steps to use the placeholder from the expansion.

To find out whether an expansion is included or needs to be downloaded, check the [[Plugins using PlaceholderAPI|Plugins-using-PlaceholderAPI]] page.
If the expansion is listed, look at the provided link. If the link shows a box icon, the expansion is included with the plugin and should work automatically (unless the plugin author states otherwise).
If it shows a shield icon, you’ll need to download the expansion from the eCloud. Just copy the command provided and run it in your server’s console or in-game.

## Use Expansion
Using placeholders from plugins or expansions is simple. Just place the right placeholder format (like `%player_name%`) in any setting that supports it. Check the plugin's manual or wiki to see where placeholders can be used.