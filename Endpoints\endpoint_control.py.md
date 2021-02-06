# Endpoint Control

Endpoint control is the main flask routes file, controlling each endpoint for, at the moment, the web app webpages. It also contains some endpoints relevant for API actions such as the daily show notification and refreshing today_shows. 

## Endpoint: index

Index, accessed via "/" fetches data for each of the three parts of the web app:

- Today's Shows - Using TodayOutput
- All Shows - Using All OD and All Live shows within the allshows.py file
- Tags - To fetch each tag ready for displaying the OD shows catagorised in their tag

To complete, it renders the template index.html, passing in Jinja2 elements covering the above 3 points

## Endpoint: /add (Depreciated)

This endpoint has been depreciated since seperation of the selection of Live TV vs. On Demand was taken place. Live shows are added via /live and on demand via /od