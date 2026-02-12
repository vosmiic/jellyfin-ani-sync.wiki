Welcome to the jellyfin-ani-sync installation and config wiki.
If you have not already installed Ani-Sync, please do so by following the instructions in the repo readme.

# Setup
## TLDR of the below
1. Create provider/service app
2. Enter client ID and secret in plugin config
3. Authorize each user
4. Change each users settings (more info [here](#user-general-configuration))
## Ani-Sync authentication
### API endpoint
This is the endpoint that the services will use to communicate with the AniSync plugin. This will only be used in the redirect URL, so that the providers are able to return an access token to the server during the authentication process.

If you and your users are connecting to the server over the local network (or via VPN) then you probably do not need to change this value as the plugin will be able to automatically detect the appropriate redirect URL to use.

If you and your users connect via the internet though, you will need to change this value. 

You will need to supply the the IP address or DNS name of the server (this can be found in your address bar when connecting to the server). This value must start with either `http://` or `https://`, and must end with a port (e.g. `:8096`) or extension (e.g. `.com`, `.xyz`).

A valid URL will look similar to one of the following:
* `https://myjellyfinserver.com`
* `http://myjellyfinserver:8096`
* `https://12.234.345.45:8196`

You can test if the endpoint is valid afterwards by visiting `<endpoint>/AniSync/apiUrlTest` (e.g. `https://myjellyfinserver.com/AniSync/apiUrlTest`) and you should see a confirmation message.

### Anime List Save Location
~~Setting this value is **highly** recommended~~ (you no longer need to set this, a default folder is now used located in the server cache) as it uses the publicly available [anime lists](https://github.com/Anime-Lists/anime-lists) to lookup anime. When used in combination with the [anime-offline-database API](https://github.com/BeeeQueue/arm-server) it makes anime detection almost 100% (it will only find incorrect shows if the data stored in the two databases is incorrect).

The plugin will create a small (<10 MB) XML file that contains many references to other anime tracking services.

Hopefully it goes without saying, but please do contribute to all of the repositories listed above. It helps everyone using the services to create better programs and increases accuracy.

Please also read about [which metadata downloaders are best to use with this plugin](https://github.com/vosmiic/jellyfin-ani-sync/wiki/Metadata-Downloader-Compatibility), as this directly ties with this feature.

### Client ID and Client Secret
This is the client ID and secret that is given to you after creating your provider/service app. More information about how to create a provider/service apps can be found [here](https://github.com/vosmiic/jellyfin-ani-sync/wiki/Providers-Setup).
Users will authenticate off of the app that belongs to the client ID and secret. These values should be kept safe and away from users.

**!! Do note that AniSync stores the client ID and secret in plain text values on the server. Please make sure nothing apart from the Jellyfin server can access these details !!**

### App Name (Shikimori only)
Shikimori requires that each API call has a custom user agent header containing the API app name. Please enter the name off your app created in Shikimori exactly as it is presented on the website, otherwise your app may be disabled.

### User
Each user has separate configuration for the plugin.

### Authorize
Authorize the selected user against the app (identified by the client ID and secret).

You should authenticate one user at a time. You must wait for the user to complete authentication before attempting to authenticate another user.

A URL will be generated and appear below the button. The selected user would then open the URL (this will require the server admin to share the URL with each user that wants to be authenticated) and sign in to the provider/service and allow the app to read/update their anime list.

After the user allows the app, the provider/service will redirect to your Jellyfin server with an access token. This is then stored by the plugin, to authenticate API calls.

**!! AniSync also stores the access tokens in plain text on the server. Please also make sure nothing apart from the Jellyfin server can access these details. Anyone with access to the tokens will have control over the authenticated users provider/service account. !!**

### Test Authentication
After the user has authenticated, you can test the authentication to make sure everything went well. You should be greeted with the authenticated users provider/service username. If you are not, please try authenticating again.

## User general configuration

### Enable User Authentication Pages?
Ticking this will enable user authentication pages which allow users to authenticate themselves via an additional menu. Only providers that have been setup (client ID and secret are present) will display to the users (apart from Kitsu since it requires no setup).
This requires the [plugin pages plugin](https://github.com/IAmParadox27/jellyfin-plugin-pages) installed.
Steps to get user authentication pages working:
1. Add the [plugin pages plugin](https://github.com/IAmParadox27/jellyfin-plugin-pages) manifest to your Jellyfin server.
2. Install the "File Transformation" and "Plugin Pages" plugins.
3. Tick the "Enable User Authentication Pages?" option in the AniSync plugin settings.
4. Restart your Jellyfin server.

**Note: Unticking the "Enable User Authentication Pages?" option requires restarting your Jellyfin server.**

### Only change shows in Plan To Watch?
Ticking this will mean that AniSync will only update anime that is the users plan to watch list. If AniSync finds an anime that is not in the users plan to watch list, no action will be taken.

If possible, this value should be ticked. It should prevent incorrect anime from being updated (the plugin searches for anime using the Jellyfin show/movie name, so we cannot guarantee the correct anime will be found by the API).

### Automatically set completed shows as rewatching?
If this value is ticked, and the plugin detects the anime you have watched in Jellyfin has already been watched according to the provider/service, the anime will be marked as `Rewatching`. Once the anime is completed, the `Rewatch Count` value will be increased by 1.

If this value is un-ticked, the plugin will ignore the anime as you have already watched it.

### Libraries to check
You can check libraries that the plugin will monitor and will only activate if you watch a movie/TV show from one of the ticket libraries. Useful if you have anime-only libraries.

**We highly recommend either this setting or the `Only change shows in Plan To Watch` is utilized (the best case scenario would be to use both).** If neither are used, you will get erroneous data being added to your anime list. The only scenario that neither setting is used is if you only have anime in your Jellyfin libraries, and don't mind if the plugin rarely updates an incorrect anime on your list.

## Provider specific options
### Shikimori
1. **Shikimori App Name** - The name of the app you created and are authenticating with. The Shikimori API requires this to be sent as a header. It can cause your app to be blocked from using the API if the app name is not included in all calls.
### Simkl
1. **Update all episodes to current point** - Simkl supports marking individual episodes as completed. Setting this option to true will set all previous episodes as completed as well as the currently watched episode. For example, if you watched episode 10 of a show and you did not tick this option episode 10 will be marked as watched while 1-9 will not be set. With this option marked episodes 1-10 will be marked as watched.