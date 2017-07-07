This is designed simplify repetitive work by creating a template for the desired information.

## Login 
This uses the AP dev azure environment to authenticate users.

## Create New Quick View
Name and at least one field are required to be able to Validate the form. When the form is saved it will be sent to the back end here: `https://github.com/tcallan/HL7Api` to be saved though a pseudo CQRS style framework. Any number of fields can be added to the form in order to get the desired result.

## Search Quick View
Searches all quick views that have been created by all users. Anyone can `Use` any quick view regardless of who create the view.