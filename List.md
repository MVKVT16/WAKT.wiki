## list.html
Not notable
## list.scss
Not notable
## list.js
**Main function**  
Get artwork information from the API and present them in a list.

**checkString(data, standard)**    
Checks if data is empty or not. If it is empty, standard is returned instead.    
@parameter data - A string.     
@parameter standard - A string to be displayed if data is empty.    
@return str - The string to be displayed.    

**addTags(artwork, li)**    
Adds tag that shows if the artwork has coordinates and if these has been reported as wrong.   
@parameter artwork - The JSON object which contains the artwork information.    
@parameter li - The list object which should contain the tag.    

**addInfoToList(artwork, li)**    
Adds name, artist and year of an artwork to a list object.    
@parameter artwork - The JSON object which contains the artwork information.    
@parameter li - The list object which should contain the information.    

**addArtworkToList(data, lists, has_coords)**    
Appends all the artwork to the list.    
@parameter data - All the JSON objects which contains the artwork information.    
@parameter lists - The lists with artworks from ÖDOK.    
@parameter has_coords - Shows if the artwork has coordinates or not.    

**checkListEnd(lists)**    
Decides what to do when we have reached the end of a list. It depends on if the user used the function "search" or "search nearby" on the previous page and if any artworks has been found.   
@parameter lists - The lists with artworks from ÖDOK.    

**getArtworks(offset)**    
Loads artworks from the API into the list of artworks.    
@parameter offset - how many artworks that are in the list.    

**loadFirstArtworks()**    
Checks if the user used the "search nearby" method. If so, get unlocated artworks nearby. Else, if the user used the "search" method, get artworks by using the function getArtworks.     

**loadMoreArtworks()**    
Loads more artworks to the list if the user scrolls down.    
