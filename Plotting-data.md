JavaScript libraries D3 and Leaflet were used to bring life to the USGS dataset. The code described below led to the development of the automatically updating earthquake map:

![quake-map](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Screenshots/quake_map.png)

## Resources/[logic.js](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/logic.js)
The data comes from the USGS earthquake API.

    // Define the USGS earthquake data URL
    var quakeURL = "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson";

The data would eventually be passed to a function called "createFeatures". This function assigns a marker to the coordinates of each earthquake. The group of markers eventually become a map layer distinct from the base layers of the map. To create the layer of markers, the first step in the function is to create an empty array.

    function createFeatures(earthquakeData) {
        // (1) Create an empty array
        var earthquakeMarkers = []; 
    }; 

Second, it uses a function called "customColors" to assign colours to the earthquakes based on their magnitudes.

    function createFeatures(earthquakeData) {
        // (1) Create an empty array

        // (2) Create a function that will be used to colour the markers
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

Third, it loops through the earthquake data and assigns a circle marker to each earthquake coordinate.

    function createFeatures(earthquakeData) {
        // (1) Create an empty array
        // (2) Create a function that will be used to colour the markers

        // (3) Loop through the earthquakeData array...
        for (var i = 0; i < earthquakeData.length; i ++){

            // (3a) Create a circle marker for each earthquake coordinate with radius proportional 
            // to the magnitude of the earthquake
            var marker = L.circleMarker([earthquakeData[i].geometry.coordinates[1],  // latitude
                                         earthquakeData[i].geometry.coordinates[0]]); // longitude
        };
    };

Notice that the circle marker creates an array of coordinates. Because the JSON object lists longitude *before* latitude, the order has been edited in the array of each circle marker. 

And because each circle marker has to reflect the magnitude of each earthquake based on colour and radius, additional specifications were added. The radius was magnitude multiplied by a factor of three to make them more visible in the world map.

    var marker = L.circleMarker([earthquakeData[i].geometry.coordinates[1],
                                         earthquakeData[i].geometry.coordinates[0]]{

        // Use customColor function to assign colours to circles based magnitude
        color: customColor(earthquakeData[i].properties.mag),
        fillColor: customColor(earthquakeData[i].properties.mag),
        fillOpacity: 1,

        // Radius of each circle is based on the magnitude of the earthquake
        radius: earthquakeData[i].properties.mag * 3
        });

For each earthquake, a tooltip/pop-up was added such that a reader clicking on the circle would see more information about it (i.e., location, magnitude, depth, significance, time of occurrence).

    var marker = L.circleMarker([earthquakeData[i].geometry.coordinates[1],
                                 earthquakeData[i].geometry.coordinates[0]]{<see specs above>})

        // Chain a tooltip for each circle containing more information about the earthquake
        .bindPopup("<h3>" + earthquakeData[i].properties.place + 
                  "</h3><hr><p>Magnitude: " + earthquakeData[i].properties.mag + 
                  "<br>Depth: " + earthquakeData[i].geometry.coordinates[2] + "km
                  <br>Significance: " + earthquakeData[i].properties.sig + 
                  "<br>Time: " + new Date(earthquakeData[i].properties.time)+ "</p>");

Each marker (following colour and size specifications; accompanied by a tooltip) was then added to the empty list created in step 1.

    function createFeatures(earthquakeData) {
        // (1) Create an empty array
        // (2) Create a function that will be used to colour the markers

        // (3) Loop through the earthquakeData array...
            for (var i = 0; i < earthquakeData.length; i ++){

               // (3a) Create a circle marker...
                var marker = L.circleMarker([earthquakeData[i].geometry.coordinates[1],
                                             earthquakeData[i].geometry.coordinates[0]]{<see specs above>})
                             .bindPopup(<additional earthquake information>);

               // (3b) Add each marker to the empty array
               earthquakeMarkers.push(marker);
           };    
    };

The fourth step is creating a layer group containing the markers. This makes adding overlay layers easy because markers do not need to be added removed individually.

    function createFeatures(earthquakeData) {
        // (1) Create an empty array
        // (2) Create a function that will be used to colour the markers
        // (3) Loop through the earthquakeData array, create markers representing earthquakes

        // (4) Create an earthquake layerGroup
        var earthquakes = L.layerGroup(earthquakeMarkers);
    };

Lastly, the createFeatures function sends the earthquake marker layer to another function called "createMap".

    function createFeatures(earthquakeData) {
        // (1) Create an empty array
        // (2) Create a function that will be used to colour the markers
        // (3) Loop through the earthquakeData array, create markers representing earthquakes
        // (4) Create an earthquake layerGroup
        // (5) Send the earthquakes layer to the createMap function
        createMap(earthquakes);
    };