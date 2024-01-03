# Missing and Duplicate Episodes
![Missing and Duplicate Episodes Page](MissingAndDuplicateEpisodes.png)

This tab of the system is used for identifing missing and duplicate episodes in your library.

Refresh file counts will search the destination directories for episodes, match them to the database and update file counts of each episodes.

Missing episodes are then episodes with a file count of 0 and duplicates are episodes with a file count greater than 1.

Since there can be a lot of missing episodes, there are filters in place to narrow down the results. These are:
  
  * *Hide not yet aired:* This hide all episodes with a first air date in the future.
  * *Hide season 0:* This hides all episodes in season 0, usually specials.
  * *Hide episodes ending with (2):* If the name of the episode ends with (2) then it will be ignored. While TV Sorter supports double episodes, this is only if the filenames are in a format that contains both numbers.
  * *Hide locked shows:* Hides all episodes from shows that are locked.
  * *Hide entire missing seasons:* If an entire season of a show has a file count of 0, none of the episodes from that season are displayed.
  
The options you select are saved.