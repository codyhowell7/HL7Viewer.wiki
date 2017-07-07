The Menu component controls the navigate between the various parts the site, as well handling adding messages, resetting the session, copying messages and switching between messages.

## Add Message
This will bring up another text box in Message View to paste another message or set of messages.

## Import File
This will read HL7 messages from a text file (.txt) or hl7 (.hl7) file. It will disable the ability to switch between messages. This is a performance requirement for parsing 1,000+ messages at a time. This feature will mostly be used in conjunction with the `Find All` function to display how many times a certain query appears in all of the messages. This method of importing parses at a rate of 1,000 messages/s up to about 20,000 depending on the size of the messages.

## Reset Session
This sends a `RESET_STATE` action to the redux store which each reducer should have implemented to clear all state and return as if you just opened the page.

## Copying 
When copy is selected the user will go through a prompt to select the desired end result of the copy. A notification will be displayed, showing how many messages were copied successfully.