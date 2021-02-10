# Endpoint Control

Endpoint control is the main flask routes file, controlling each endpoint for, at the moment, the web app webpages. It also contains some endpoints relevant for API actions such as the daily show notification and refreshing today_shows. 

## Endpoint: index

Index, accessed via "/" fetches data for each of the three parts of the web app:

- Today's Shows - Using TodayOutput
- All Shows - Using All OD and All Live shows within the allshows.py file
- Tags - To fetch each tag ready for displaying the OD shows categorised in their tag

To complete, it renders the template index.html, passing in Jinja2 elements covering the above 3 points

## Endpoint: /add (Depreciated)

This endpoint has been depreciated since separation of the selection of Live TV vs. On Demand was taken place. Live shows are added via /live and on demand via /od

## Endpoint: /live/search

Live/Search is used to search for the live show the user has entered. 

It takes in, via POST, the name of the show, plus the service it belongs to. Here, the service will be the Freesat equivalent service number derived from their TV Guide API. 

The SearchShows class will handle the searching of each day for the show, the user simply selects the Channel and enters the name of the show they wish to enter into the show planner. 

## Endpoint: /live

The Live endpoint is used for adding and removing live shows. In order to carry this out, there are two methods in use; POST for adding a new live show and DELETE for deleting a pre-created show from the database. 

This is an enhanced endpoint which depreciated the /add endpoint.

### Method: POST

This function begins by fetching using the selected event ID and service from the UI and using it to search for the full show details associated with the show. Once found, the AddLiveShow class is used to prepare the format ready for saving to DB, followed by fetching the channels associated with the live show. 

If this wasn't to work, success would be turned to false and a HTTP 400 response will be sent back to the UI for an appropriate response to the user. The show being found will return a HTTP 201 to signify the addition. 

### Method: DELETE

Using the Live Show ID, the user's requested LiveShow will be removed from the database using the Database class DeleteLiveShow.

## Endpoint: /live/today

Live Today is invoked via a CRON/Systemd Job which runs through the shows stored in the LiveShows Table, and checks whether they are on, and the next episode/series. 

If they are, they will be added to the TodayShows table ready for display to the user on the main app page

## Endpoint: /od

OD (short for On Demand) is used to control On Demand Show integrations. 

### Method: POST

As expected, this method allows for the addition of a new On Demand show into the database. 

This method will gather the JSON data and send it to ShowsDB.AddODShow - this being a simpler class call than the Live shows equivalent as the data can be entered near-to identical to how the user has provided the data. 

### Method: PUT

PUT allows for the updating of an On Demand show. This uses the Progress class within ShowsDB and will update the show on series, episode and if they are watching/not watching it currently

### Method: DELETE
A simple method to delete the show they have selected

This deletes using the ShowID from the database