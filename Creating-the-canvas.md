Visualising data on a map requires a canvas onto which the map is rendered. In this case, index.html is the canvas where the content is directed from events in Resources/[logic.js](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/logic.js). Resources/[style.css](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/style.css), on the other hand, formats index.html so that when the map and the layers are rendered, they look as they are intended.

__NB:__ Once index.html and style.css are created, the map will not appear because it has not yet been loaded. logic.js is required to make the map and its markers to appear.

## [index.html](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/index.html)
### Head
The `<head>` section of index.html contains `<meta>` HTML tags that provide additional settings for different browsers, the character set used, and how the screen is viewed on different devices. These settings are automatically filled in by Visual Studio Code.

An additional meta setting was added because USGS earthquake data is updated every five minutes. The extra script makes the map reload *automatically* every five minutes. Hence, if an earthquake occurred within the last five minutes, it will be loaded onto the map without the need to manually hit the refresh button of the browser.

    <!-- Update page every five minutes (300sec) -->
    <meta http-equiv = "refresh" content = "300">

#### CSS scripts
Aside from meta settings, the `<head>` also contains the links to the CSS files used to format index.html. The custom and the Bootstrap CSS codes are defined, as well as the CSS for Leaflet.js.

    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.0.0-rc.3/dist/leaflet.css">

    <!-- Custom CSS -->
    <link rel="stylesheet" type="text/css" href="Resources/style.css">

    <!-- Bootstrap -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

### Body
The `<body>` section of index.html is composed of two sections, the hero section and the map section. 

#### Hero section 
This section contains introductory text about earthquakes and the USGS data on a background containing an image of an earthquake-cracked road in Trinidad and Tobago. It also contains a "Start" button that directs the reader to the map. Setting index.html up closely followed the code as described in the [UFO-Sightings project wiki](https://github.com/rochiecuevas/UFO_Sightings/wiki/2.-Developing-the-landing-page) and will not be detailed here. 

#### Map section
This section, which is relatively short, just contains a div HTML tag with id selector set to "map". This is where the map with the tile layers and the earthquake data overlay are added through D3.js and Leaflet.js.

    <section id = "map">
        <!-- Insert map here -->
        <div id="map"></div>
    </section>

#### JavaScript scripts
Just before the closing `</body>` HTML tag and right after the hero and the map sections, JavaScript scripts that call the [D3.js](https://d3js.org/) and the [Leaflet.js](https://leafletjs.com/) libraries are found.

    <!-- D3 JS -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/d3/4.5.0/d3.min.js"></script>

    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.0.0-rc.3/dist/leaflet.js"></script>

The code for calling the API for Mapbox is also found in this part of index.html, as well as the code for calling the JavaScript file used for plotting the data and creating the map layers.

    <!-- API Key -->
    <script type="text/javascript" src="Resources/config.js"></script>

    <!-- Custom JS -->
    <script type="text/javascript" src="Resources/logic.js"></script>

## Resources/[style.css](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/style.css)
style.css is the custom CSS for this project. It provides formatting information for the different contents of index.html, referred to by their HTML tags. Developing the [custom CSS for the hero section of index.html](https://github.com/rochiecuevas/UFO_Sightings/wiki/2.-Developing-the-landing-page) has been described previously and will not be detailed in this project.

On the other hand, the map section contains a legend for the earthquake magnitudes and their colour assignments. The legend is assigned to the "info-legend" class selector. Hence, in CSS, it is referred to by ".info-legend", where the period indicates that it is a class selector.

The legend is positioned on the bottom-right of the map, directly on water somewhere in the south Pacific Ocean east of New Zealand; hence the legend looks elegant and uncluttered with a transparent background and white text.

    .info-legend {
     background-color: transparent;
     line-height: 18px;
     color: white;
     }

Each element in the array of earthquake magnitude ranges is referred to as the jth element in that array (refer to [logic.js](https://github.com/rochiecuevas/USGS-earthquakes/blob/master/Resources/logic.js)). Therefore, formatting these elements required adding "j" in the CSS file when referring to each element.

    .info-legend j {
    width: 18px;
    height: 18px;
    float: left;
    margin-right: 8px;
    }
