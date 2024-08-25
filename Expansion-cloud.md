## About
PlaceholderAPI uses an expansion-cloud (A file that has all kinds of expansions stored), to download dlls-files, that contain the placeholders for it to use.

The expansion-cloud can be seen under https://github.com/PlaceholderAPI-SL/ECloud/blob/main/data.yml

## How it works
PlaceholderAPI connects to the ecloud on startup of your server, to check if the cloud is available and how many expansions are available on it.  
If you run `/papi ecloud <expansion>` PlaceholderAPI will connect to the site to first check if the specified expansion exists and then downloads it if it does.  
Note that not all listed expansions are on the ecloud. Some are in the corresponding plugin itself and are registered on the startup of the server.

You can disable the connection to the cloud by setting `ConnectToEcloud` in the config-7777.yml to false.

## Adding your own expansion
You can add your own expansion to the expansion-cloud for others to use.  
In order to do that, you have to follow those steps:
1. Make sure you have created a seperate dll-file like explained on the page [[PlaceholderExpansion]].
2. Create an account on github, or log in, if you already have one.
3. Go to this page and [`Create a pull request`](https://github.com/PlaceholderAPI-SL/ECloud/pulls).
4. Fill out the required information. Written in the README.
5. Click on `Submit`

Your expansion is now uploaded and will be reviewed by a moderator.  
If everything is ok will your expansion be approved and will be available on the ecloud for PlaceholderAPI*.

(Note that every expansion needs to end with -Ecloud.dll to be considered valid)

### Download with PlaceholderAPI
This is the easiest of both methods since it requires the least amount of effort.  
Run the following command in-game or in your console to download a specific version:  
`/papi ecloud <expansion>

### Download manually
To download an expansion manually, you first need to have the DLL.  

Finally, stop your server, upload the dll to the folder in `/.config/EXILED/Plugins/Expansions` (Make sure to delete the old dll, if there's already one) and start the server again.