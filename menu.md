The Menu component controls the navigate between the various parts the site, as well handling adding messages, resetting the session and copying messages.

## Add Message
This will bring up another text box in Message View to paste another message or set of messages.

## Reset Session
This sends a `RESET_STATE` action to the redux store which each reducer should have implemented to clear all state and return as if you just opened the page.

## Copying 
When copy is selected the user will go through a prompt to select the desired end result of the copy. A notification will be displayed, showing how many messages were copied successfully.