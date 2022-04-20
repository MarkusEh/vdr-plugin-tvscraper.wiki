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
* An entry in override.conf is required: "substitute;Das Kabinett des Dr. Parnassus;Das Kabinett des Doktor Parnassus"
* Note: Real good search engines know that "Dr." is the same as "Doktor", and find such matches. For this plugin, that feature is out of scope, you have to use override.conf or rename the recording

Example 3:
* In the EPG, the event is displayed as "Tatort: Kartenhaus"
* The plugin will search for "Tatort", to find the correct TV Show
* The text "Kartenhaus" will be used to find the correct season/episode

## Identify the correct match
Far each entry in the list of possible matches a probability between 0 and 1 is calculated. This is done in several steps.
### Step 1: Use information returned by the search API
Which information is returned depends on the database. The plugin uses everything available, like:
* Text (Name, alias names, original name)
* Year
* Vote average and vote count
The plugin compares the probability of the best match with the probability of the second best match.
If the distance is high enough, the best match is found.
Otherwise, step 2 is applied:
### Step 2: Use additional information, which is cached in the plugin's database
For all possible matches with a probability near to the probability of the best match additional information is used to re-calculate the probability. Such additional information is cached in the plugin's database, and includes:
* Duration
* Actors
* Director, writer
* Text (add Tagline)
* Vote average and vote count

Again, the plugin compares the probability of the best match with the probability of the second best match.
If required (the distance is not high enough), step 3 is applied:
### Step 3: Use additional information, which must be retrieved from the internet databases
Currently, this applies only to the episode list. This is not cached in the plugin's database, as it is rather large and not required in most cases.
So, for TV shows, an additional 
