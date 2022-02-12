Welcome to the jellyfin-ani-sync installation and config wiki.
If you have not already installed Ani-Sync, please do so by following the instructions in the repo readme.

# Setup
## TLDR of the below
1. Create MyAnimeList app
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

### Client ID and Client Secret
This is the client ID and secret that is given to you after creating your MyAnimeList app. More information about how to create a MyAnimeList app can be found [here](#myanimelist).
Users will authenticate off of the app that belongs to the client ID and secret. These values should be kept safe and away from users.

**!! Do note that AniSync stores the client ID and secret in plain text values on the server. Please make sure nothing apart from the Jellyfin server can access these details !!**

### User
Each user has separate configuration for the plugin.

### Authorize
Authorize the selected user against the app (identified by the client ID and secret).

A URL will be generated and appear below the button. The selected user would then open the URL (this will require the server admin to share the URL with each user that wants to be authenticated) and sign in to MyAnimeList and allow the app to read/update their MyAnimeList anime list.

After the user allows the app, MyAnimeList will redirect to your Jellyfin server with an access token. This is then stored by the plugin, to authenticate API calls.

**!! AniSync also stores the access tokens in plain text on the server. Please also make sure nothing apart from the Jellyfin server can access these details. Anyone with access to the tokens will have control over the authenticated users MyAnimeList account. !!**

### Test Authentication
After the user has authenticated, you can test the authentication to make sure everything went well. You should be greeted with the authenticated users MyAnimeList username. If you are not, please try authenticating again.

## User general configuration

### Only change shows in Plan To Watch?
Ticking this will mean that AniSync will only update anime that is the users plan to watch list. If AniSync finds an anime that is not in the users plan to watch list, no action will be taken.

If possible, this value should be ticked. It should prevent incorrect anime from being updated (the plugin searches for anime using the Jellyfin show/movie name, so we cannot guarantee the correct anime will be found by the API).

### Automatically set completed shows as rewatching?
If this value is ticked, and the plugin detects the anime you have watched in Jellyfin has already been watched according the MyAnimeList, the anime will be marked as `Rewatching`. Once the anime is completed, the `Rewatch Count` value will be increased by 1.

If this value is un-ticked, the plugin will ignore the anime as you have already watched it.

### Libraries to check
You can check libraries that the plugin will monitor and will only activate if you watch a movie/TV show from one of the ticket libraries. Useful if you have anime-only libraries.

**We highly recommend either this setting or the `Only change shows in Plan To Watch` is utilized (the best case scenario would be to use both).** If neither are used, you will get erroneous data being added to your MyAnimeList account. The only scenario that neither setting is used is if you only have anime in your Jellyfin libraries, and don't mind if the plugin rarely updates an incorrect anime in MyAnimeList.

# Providers Setup
## MyAnimeList
### Create App
1. Create an app by going to into your [API settins in MyAnimeList](https://myanimelist.net/apiconfig)
2. Enter an appropriate name. The app type should be `web`. Make sure you enter a full description, as MyAnimeList staff can check the app to make sure the API is being used correctly. Set `non-commerical` and `hobbyist`, unless you are using the plugin differently.
3. The `App Redirect URL` should be in the following format: `<endpoint>/AniSync/authCallback` (e.g. `https://myjellyfinserver.com/AniSync/authCallback`). Your endpoint can be found by following the instructions while setting up your [API endpoint](#api-endpoint).
4. Make sure that all of the information is correct. MyAnimeList staff may remove your app if you are found to not be complying by the TOS.
## Retrieving the client ID and secret
Access the newly created app, and copy the `Client ID` and `Client Secret`. 