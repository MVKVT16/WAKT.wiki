Display a clickable map for editing artwork coordinates.
## edit-position.html
Not notable
## edit-position.scss
Not notable
## edit-position.js
**Main function**  
Display a clickable map and collect location if provided by the user. 

**logoutListener()**    
Listens for the logout event. If the logout event is called the user has logged out

**confirmAnonymous()**    
Shows the confirm-change-popup for anonymous users. It is to allow them to easily log in to make direct changes.

**confirmLoggedIn()**    
Shows the confirm-change-popup for logged in users. Difference is that it only shows the confirm and cancel options.

**saveEdit()**    
Checks the position and uses the api to save this position.

**earlierPostion()**    
Places a marker on the artwork's earlier position, if the artwork has coordinates.

**onLocationFound(e)**    
Puts a marker on the position of the user when the position is found.
@parameter e - An event object



**$('#select-pin-button, #select-position-button').click()**  
Display popup for confirmation of changes.

**confirm.click()**  
Send the new locations to Wikipedia and display message that changes are being processed.

