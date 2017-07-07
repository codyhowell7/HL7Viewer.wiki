The standard view contains the parse message in an accordion style to easily navigate and understand the content of the message.

## Message View Highlight
Clicking on the segment header will open all of the fields associated to that segment, this continues until there are no more levels to display. Once the lowest level of a certain field is reached, the accordion will highlight the value in the message view.

## Copy
Right clicking on a field, component, etc. will bring up the option to copy that area of the message. There will then be a notification displaying if the copy was successful.

## Redux
The state of each accordion is stored in the state store.
The store is only populated when the level is available to click on to reduce the amount of data immediately going to the store on parse.

For example: When the PV1 segment accordion is clicked all of the fields under PV1 will be added to the state store so they are all ready if a user clicks any of them. If a field has components, they will only be added to the store when the field is clicked.