## search-map.html
Not notable
## search-map.scss
Not notable
## map.js
**init()**  
Initialize a map with Leaflet and OpenStreetMap. 

**addMarkerByClick()**    
Enables the user to place a marker on the map.

**addLocate()**   
Adds a button for user geolocation.

**fitSweden()**   
Make Sweden fit within the map bounds.
  
**addGeoJSON(data)**    
Add the data from Offentligkonst.se API.    
@parameter data - A geoJson object.

**addAllArtworksClustered()**    
Collect all the markers and group them.

**addMarkerByClick()**    
Add a marker by clicking/tapping the screen

**makePopup(info)**    
Returns the popup that should be displayed if an artwork is pressed on the map.    
@parameter info - info about an artwork.    
@return popup - how the popup should look and what it should contain.    

**makeMarker(info, marker)**    
Configures an marker for an artwork that is shown on the map.    
@parameter info - info about an artwork.    
@parameter marker - the marker for the artwork.
