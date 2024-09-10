## About
PlaceholderAPI uses an expansion cloud, a website that stores various expansions, to download `.dll` files containing placeholders.

You can view the expansion cloud at https://papi-website.vercel.app/.

## How it works
PlaceholderAPI connects to the eCloud when your server starts to check its availability and see how many expansions are available.
If you run `/papi ecloud download <expansion>`, PlaceholderAPI will check if the specified expansion exists on the site and download it if it does.
Note that not all expansions listed on the eCloud are hosted on github; some are included in the corresponding plugin and are registered when the server starts.

You can disable the connection to the eCloud by setting `ConnectToEcloud` to `false` in the `config-<port>.yml` file.

## Adding your own expansion
You can add your own expansion to the expansion cloud for others to use by following these steps:
1. Create a separate .dll file as explained on the [[PlaceholderExpansion]] page.
2. Create a Discord account or log in if you already have one.
3. Join our Discord server.
4. Provide the required information as outlined in the /create command.

Your expansion is now uploaded and will be reviewed by a moderator. If everything is in order, your expansion will be approved and made available on the eCloud for PlaceholderAPI to be downloaded automatically by anyone using the command.

(Note: Every expansion must end with -Ecloud.dll to be considered valid.)

### Download with PlaceholderAPI
This is the simplest method as it requires the least effort. Run the following command in-game or in your console to download a specific version:
`/papi ecloud download <expansion>`

### Download manually
To manually add an expansion:

1. Upload the .dll file to the `/.config/EXILED/Plugins/Expansions` folder (make sure to delete any existing .dll file for the expansion if it's already there).
2. Restart your server.