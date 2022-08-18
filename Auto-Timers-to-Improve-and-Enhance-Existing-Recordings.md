* You have recordings with errors, and would like to get them without errors?
* You have SD recordings, and would like to have them in HD?
* You have some recordings of a collection, and would like to have the missing movies in this collection?
* You have some episodes of a TV show, and would like to get the missing ones?

If yes, read on. The plugin can create timers for this.

## Settings in the plugin setup menu

### "Create timers to improve and complement recordings":
Default: "no".
Select "yes" to activate this feature. Note: This might result in many new timers.
The following settings give you some control:

### "HD channels":
You can select which channels send in HD.
Default, if you never used this menu: All channels with names ending in "HD" are HD channels.
Once you used this menu, the HD channels are saved. All new channels are considered as SD, until you change them to HD in this menu.

### "Recording folders to improve":
Here you can exclude folders, to avoid too many / unwanted timers.
Default: All folders are included, except you explicitly exclude them here.

### "TV shows to record":
Here you can select TV shows, for which missing episodes will be recorded.
Default: The missing episodes are not recorded. Except for TV shows where you explicitly enable this here.

### "ScrapChannels":
While this is a general setting, and not only for creating auto timers, it has also an effect on auto timers:
Auto timers are created only for successfully scraped events (we know the movie / TV episode). If you disable a channel here, the events in this channel will not be scraped -> we don't know the movie / TV episode -> no timers will be crated

## Additional hints:

### Timers created, which you don't need?
In this case, disable the timer. Don't delete the timer, the plugin will re-create deleted timers

### Priority of timers?
The timers created have priority 10.

### Path of timers?
As default, timers will record in the same path as the recording that caused the timer is in.
To change this default, you can use the plugin parameter "autoTimersPath". Example:
--autoTimersPath="example~autoTimerRecordings"
