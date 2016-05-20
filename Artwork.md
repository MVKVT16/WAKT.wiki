The artwork page. Displays most artwork information and buttons for editing data.

## artwork.html
Not notable
## artwork.scss
Not notable
## artwork.js

**Main function**  
Generate html and collect data to display artwork information. 

**checkReported(artwork)**    
Checks if the provided artwork has been reported as having wrong coordinates. Based on the artwork having wrong coordinates or not the #report-position-button displays different text.    
@parameter artwork - A json file containing information about an artwork.

**changeReported(artwork)**    
Changes the reported parameter for an artwork if the button is clicked. If it was reported and the button is clicked it is set to not reported and vice versa.    
@parameter artwork - A json file containing information about an artwork.    

**showReportedPopup(artwork)**    
Shows a popup that asks the user to confirm if the user wants to report or unreport the coordinates for artwork.    
@parameter artwork - A json file containing information about an artwork.    

**showHistoryPopup()**    
Shows the history popup which shows all the times the coordinates of an artwork has been altered.    

**getWikiPage(id, callback)**    
Uses the artwork's wikipage as a parameter in the callback function.    
@parameter id - the id of the artwork.    
@parameter callback - the function which should use the artwork's wikipage as parameter.    

**getFirstProp(jsonObj)**  
Used to get the first element in a json object.    
@parameter jsonObj - a json object.  
@return firstProp - the first element in the josnObj.   

**checkString(data, standard)**    
Checks if there is any information in data. If there is return the information in data otherwise return the data in standard.     
@parameter data - A string to be checked.    
@parameter standard - A string to be returned if data is empty.    
@return str - A string.    

**addBasicInformation(artwork)**    
Adds html to display the title, artist, year and address of an artwork.    
@parameter artwork - A json file containing the information about an artwork.    

**configButtons(artwork)**
Binds an action to the four main buttons: Edit Position, Report, History and Wikipedia. Configures links and popups.    
@parameter artwork - A json file containing information about an artwork.    

**checkCoords(artworks)**    
Checks if the artwork in question has coordinates and changes the text on the edit-position-button accordingly. If artworks has coordinates it is changed to "edit position" instead of "add position".
If the artwork has coordinates a link is added showing the coordinates.   
@parameter artwork - A json file containing information about an artwork.    

**addImageHtml()**    
Adds the basic html to show the image of an artwork.

**getCommonsAddress(str)**    
Changes the URL of the image provided into the corresponding address to wikimedia commons.
@parameter str - the source of an image.    
@return The wikimedia commons address of an image.    

**addImage(artwork)**     
Adds the image of an artwork to the page. Also adds a link to the wikimedia commons page of the image.    
@parameter artwork - A json file containing information about an artwork.    

**checkImage(artwork)**    
Checks if an artwork has an image. If an artwork does not have an image show a placeholder instead.    
@parameter artwork - A json file containing information about an artwork.    

**getDescription(artwork)**    
Gets the description of an artwork and adds it to the webpage. Priority is: 1. ÖDOK 2. Wikipedia.    
@parameter artwork - A json file containing information about an artwork.    

**$('#history-button').click()**  
Display artwork report history as a popup.
