# This page describes how the plugin finds the best match for an event.

## Create a list of possible matches
Goal is, that the correct match is in this list.
The search APIs of the supported databases are used.
Unfortunately, these APIs lack some capabilities.

Example 1:
* In the EPG, the movie is displayed as "Jackie Chan: Projekt B".
* There is nor search result for "Jackie Chan: Projekt B"
* The plugin will split the text at ":", and search for "Projekt B"
* This works, and the correct movie 21521 is in the result list

Example 2:
* In the EPG, the movie is displayed as "Das Kabinett des Dr. Parnassus"
* There is nor search result for "Das Kabinett des Dr. Parnassus"
* Here, we are lost: The plugin does not know where to split this text
* An entry in override.conf is required:
** substitute;Das Kabinett des Dr. Parnassus;Das Kabinett des Doktor Parnassus
* Note: Real good search engines know that "Dr." is the same as "Doktor", and find such matches. For this plugin, that feature is out of scope, you have to use override.conf or rename the recording
