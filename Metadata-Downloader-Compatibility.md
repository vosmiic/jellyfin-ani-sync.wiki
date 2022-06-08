This plugin works better with some metadata downloaders. The below table should help you to decide which metadata downloaders to use if you are unsure or want better compatibility with the plugin.

| Name    | Compatibility | Explanation                                                                                                                             |
|---------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| AniList | Best          | No need to use the downloaded anime list XML file; if you are using the AniList provider, we don't even need to make an extra API call. |
| TheTVDB | 2nd best      | The plugin can use the downloaded anime list XML file to find anime quickly.                                                            |
| AniDb   | 3rd best      | Will also have to use the anime list XML file, but has slightly lower compatibility compared to TheTVDB.                                |

Any metadata downloader not noted in the above table will require the plugin to manually search for the show via the providers API. While this usually leads to a show correctly being identified, we cannot guarantee results. However using any of the above metadata downloaders will result in 99.99% accuracy.