# Daily Show

The Daily Show file is used to notify the user (via the notify.py file, using Pushover) each day what they have on show tonight. 

On request the following flow is used:

- Make use of the todayOutput to get fetch all the shows on today from the todayshows table. 
- Format the text to pull the shows out of their JSON format into one sentance, seperated by commas
  - formatDisplay is used for each hours' data to pull out the shows and their equivalent names
  - This is fed back into the main formatText method which combines all the data into one string, taking off the final comma
  - If no shows pulled, will default to "FYI, you have no shows on tonight!"
- Finally, the external Notify class is called with a standard title, and the description - here referencing the formatted shows output