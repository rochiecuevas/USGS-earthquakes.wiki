JavaScript libraries D3 and Leaflet were used to bring life to the USGS dataset. The code described below led to the development of the automatically updating earthquake map:

![quake-map](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Screenshots/quake_map.png)

## Resources/[logic.js](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/logic.js)
The data comes from the USGS earthquake API.

    // Define the USGS earthquake data URL
    var quakeURL = "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson";

The data would eventually be passed to a function called "createFeatures". This function assigns a marker to the coordinates of each earthquake. First, it creates an empty array.

    function createFeatures(earthquakeData) {
        // (1) Create an empty array
        var earthquakeMarkers = [] 
    }; 

Second, it uses a function called "customColors" to assign colours to the earthquakes based on their magnitudes.

    function createFeatures(earthquakeData) {
        // (1) Create an empty list

        // (2) Create a function that will be used to colour the circleMarkers
        function customColor(radius) {
            if (radius <= 2) {return "#ffffb2"} 
            else if (radius <= 4) {return "#fed976"}
            else if (radius <= 5) {return "#feb24c"}
            else if (radius <= 6) {return "#fd8d3c"}
            else if (radius <= 7) {return "#fc4e2a"}
            else if (radius <= 8) {return "#e31a1c"}
            else {return "#b10026"}
        }; 
    }; 

Notice that the range has been hard-coded. The [earthquake magnitude range is from 1 to >8](https://www.britannica.com/science/earthquake-geology/Earthquake-magnitude). Hence, to provide an accurate visual representation of earthquake magnitude range, rather than one that dynamically changes based on the values obtained from the past 24 hours, the range values were hard-coded. The colours were set manually as well, based on the yellow to red colour palette.