**Use Case Number**: 11.01, 11.03, 11.04

**Use Case**: Edit location of item using geolocation

**Participating Actors**: Owner

**Goal**: Location of item is assigned using geolocation

**Trigger**: User adds/edits an item

**Precondition**: Owner adds an item to their inventory

**Postcondition**: Location is added to the item

**Basic Flow**:

1 User prompts System to Add or Edit an Item

2 System Returns a page where item details can be edited

3 The location field is set to a default geolocation

4 User can also select "geolocation icon" to set location using GPS

4 Data is Stored in the User's Inventory


**Exceptions**:

N/A

************************************************************************************************************


**Use Case Number**: 11.02

**Use Case**: Search for items based on current location

**Participating Actors**: Owner

**Goal**: User is able to see notifications

**Trigger**: One incoming trade that involves user as an owner

**Precondition**: One friend makes a trade involving user as an owner

**Postcondition**: The request is added to the trade request list

**Basic Flow**:

1. User goes to the Home page and then from there user goes to Trade Manager page

2. System displays the number of trade request

**Exceptions**:

1 Connection lost

1.1 Send notification when user connects to the internet

2 Before the user sees the notification, the other user deletes the trade offer

2.1 Notification is deleted and user is notified that the trade was cancelled.


************************************************************************************************************