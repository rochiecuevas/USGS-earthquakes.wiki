![cracked-road](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/earthquake.jpg)

## Introduction
The United States Geological Survey (USGS) Earthquake Hazards Programme provides real-time data about earthquakes. __Today's Earthquakes__ maps the [earthquake data](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson) collected by the USGS for the past 24 hours (updated every five minutes), and provides their magnitudes, significance, and depths.

This wiki details how __Today's Earthquakes__ was built. But first, some pre-requisites to get the earth shaking.

## Getting Started
Data on [earthquakes from the past 24 hours](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson) is publicly available in JSON format through the USGS. This data contains coordinates for each earthquake, as well as information about its depth, magnitude, significance, time of occurrence, and location description (Fig 1).

![API](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/API-screenshot.png)
Fig 1. Screenshot of the JSON-formatted data updated by USGS every five minutes

When visualising the earthquake data, ensure that the python server is running. To do so, follow the steps in Table 1.

Table 1. Steps in running the python server

|Step No.|Description|Code|
|---|---|---|
|1|Open index.html in Terminal|`USGS-earthquakes rochiecuevas$`|
|2|Activate the virtual environment in Terminal|`USGS-earthquakes rochiecuevas$ source activate PythonData`|
|3|Activate the Python server|`USGS-earthquakes rochiecuevas$ python -m http.server`|
|4|Copy the http port activated by the Python server ([http://0.0.0.0:8000/](http://0.0.0.0:8000/)) to the address box of the Firefox internet browser|![quake-map](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Screenshots/quake_map.png)|


## Files
Four files are required to map the earthquakes and to add information about them in tooltips (Table 2). The image used in the hero section of the HTML was downloaded from the [Loop T&T](http://www.looptt.com/content/10-worst-earthquakes-tt) news article, though there were no details for attribution.

Table 2. File names and their descriptions 

|File|Description|
|---|---|
|[index.html](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/index.html)|landing page containing two sections: (1) hero and (2) earthquake map|
|Resources/[logic.js](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/logic.js)|Leaflet.js and D3.js used to get information from the JSON-formatted USGS data|
|Resources/config.js|not found in the repository (stored locally); contains the API key for Mapbox|
|Resources/[style.css](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/style.css)|formatting information for the HTML file|

