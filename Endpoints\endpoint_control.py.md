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