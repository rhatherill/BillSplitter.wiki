###  Enter bill items
A bill object will be created, which will be a collection of bill items.
Each bill item will hold a description, value and list to be populated with associated attendees

### Add attendees
A collection of Attendee objects will be created from user input. It will contain the user name and price that they owe.

### Assign attendees to bill items
* multiple attendees can be added to each bill item
Against each bill item there will be a list of possible attendees, which can be selected to denote that they are responsible for that bill item.

### On completing the process, a calculation will split the bill correctly between the attendees
This process will work though the collection of bill items. Each items cost will be split between the number of attendees associated, and then added to the associated attendee's cost.

### The user will be able to view how much each attendee owes
This will be handled via a view data bound to the attendee collection.
