Welcome to the jellyfin-ani-sync wiki!

Please navigate to different parts of the wiki by using the menu on the right-hand side of this message.

## New Features
### Manual Sync
You can now manually sync your progress from/to Jellyfin/your provider watch list.
This feature is still in early development, so caution is advised.
### OVA/special support
While OVA's are supported, they have limited support and are only ever found by the plugin under certain circumstances. The show must:
1. Contain the OVA in the series parents "Related Anime" list, either as a "Side Story", "Alternative Setting" or "Alternative Version".
2. The OVA contained in the "Related Anime" list must be individual i.e. not as a general multi-episode "Series specials" item.
3. The name of the OVA in Jellyfin must be contained in the name of the OVA in the provider item. It does not have to be an exact match, unlike non-OVA series/movies.
We cannot support all variants of OVA's in all providers. There is a lot of inconsitencies in certain providers when it comes to organizing OVA's.
As we do not make an exact name match up when searching for OVA's in a providers API, you must make sure you have the recommended settings ("Only change shows in Plan to Watch list?" ticked and limit libraries to check) enabled.