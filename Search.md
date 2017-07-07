There are two styles of search `simple` and `advanced`. By default the simple search is displayed unless the user clicks the show advanced search. To remove the search filter, there is an `X` in the menu above the messages.

## Simple Search
This searches inside each field, component and sub component. This is NOT a full text search. Searches that include delimiting characters will not work. When a search finds a result, it will highlight the first instance of it and highlight where it found the search query in the `Message View` and the `Standard View`.

## Advanced Search
### Conditions
These are the main utility of the advanced search. In left text box, the user defines the field, component or subcomponent they want to search with standard notation, ie. PID.5, PID.5.1, PID.5.1.1. The user then selects the operation they want to check on that field and in the right field what they are comparing it to. An Example would be `FT1.16 != 5.1`. The length of the field in the left can also be compared against using the dropdown to the left of the field.

### Condition Groups
The user can add several conditions too accomplish more advanced queries. The `Add Condition` button will add a condition to the condition group it's inside of. This a way to group queries. All conditions in the same condition group will use the same Boolean operator. 

For example: 

    PID.5 == 1 AND PID.6 == 2.
    It is not possible to mix AND and OR within the same condition group.
    PID.6 == 1 AND PID.5 == 1 OR PID.7 != 4 ( this is not possible in the same condition group )

A Mix of different Boolean operators can be achieved by adding condition groups and switching the Boolean condition for each group as desired. 

## Redux
The state of the configuration of the advanced search gets save in the redux store after the `Search` button is click. Before that, it just uses local state.