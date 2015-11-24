###[Test Cases](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/TradeWithFriendsTest.java)

*** 

**Use Case Number**: 4.01

**Use Case**: Offer a trade

**Participating Actors**: Borrower

**Goal**: Offer a trade with a friend. One item from owner's inventory and 0 or more items from the borrower's inventory.

**Trigger**: User  wants to trade with a friend

**Precondition**: The person they want to trade with has to be their friends.

**Postcondition**: Trade is made, waiting friend to respond.

**Basic Flow**: 

1. User goes to the home page

2. User clicks on the Browse/Search People button

3. System directs user to search people activity

4. Inside the search person activity, user is able to view friends, select if they want to select people or friend

5. System displays a list of friends

6. User types the name in search bar

7. System looks for a specific person corresponding to that name

8. If that person is a friend, then the name is on the scrollable list

9. System displays that person on the scrollable list

10. User clicks on friends entry

11. System shows a popup window, with option of selecting trade with him/her

12. User decides to trade with him/her

13. System directs user to the trade activity where they can trade with friends

14. User clicks on View Trade Items to see a list of items

15. System directs user to Items to Trade activity and displays a list of items

16. User clicks on Add More items besides Friend's Items to add items from their friend's inventory

17. System directs user to the inventory page where items from their friends' inventory will appear

18. User can browse the item list and they are able to click one of the items from Friend's Items list

19. System pops up a window where user can confirm that they want to add the item to the trade item list

20. User adds the item to the trade item list

21. System adds the item to the trade item list, goes back to the Items to Trade activity

22. User select Add More button besides My Items (if they want to add some items)

23. System directs user to the inventory page where items from user's inventory will appear

24. User can browse the item list and they are able to click some items and add to the My Items list

25. System pops up a window where user can confirm that they want to add the item to the trade item list

26. User adds the item to the trade item list (if any)

27. System adds the item to the trade item list (if any), goes back to the Items to Trade activity

28. User click the Confirm button

29. System changes the trade status to "Request Sent"

**Exceptions**:

4 The person you want to trade is not a friend

4.1 Follow the steps of adding a friend (https://github.com/CMPUT301F15T10/Exchange/wiki/Friends)

6 Connection lost

6.1 Perform Offline Behaviour

16 Nothing in the friend's inventory

16.1 Prompt user to choose a different friend


************************************************************************************************************


**Use Case Number**: 4.02

**Use Case**: Receive notification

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


**Use Case Number**: 4.03

**Use Case**: Accept/Decline Trade

**Participating Actors**: Owner

**Goal**: Accept or decline a trade

**Trigger**: One trade involves user as an owner

**Precondition**: One friend made a trade involving me as an owner

**Postcondition**: Accept or decline the offer

**Basic Flow**:

1. System displays the number of trade request

2. User clicks Check Them button to see a list of trade request

3. System directs user to the Trade Request Activity and displays a list of trade requests

4. User clicks on one trade request in the trade list

5. System goes to the Current Trade activity

6. User can accept/reject the offer. If user accepts the offer, proceed to "Edit A Trade"

7. If user rejects the offer, then system pops up a window, allowing user to confirm that they want to reject the offer 

**Exceptions**:

4 Connection lost

4.1 Perform same procedure as in Offline Behaviour

6 One user accepts or declines the offer while the other user deletes or edits the offer

6.1 Notify the accepting user that the trade was not approved. 

6.2 Prompt accepting user to make a counter-offer.


************************************************************************************************************


**Use Case Number**: 4.04

**Use Case**: Counter Trade

**Participating Actors**: Owner

**Goal**: Offer a counter trade

**Trigger**: After an user declined an offer, they have an option to offer a counter trade

**Precondition**: User declined an offer

**Postcondition**: Counter trade is made

**Basic Flow**: 

1. Continued from "Accept/Decline Trade", user clicks the counter trade button when they reject a trade

2. System goes to the Current Trade activity

3. User follows the same procedure as making an offer

**Exceptions**:

3 Trade Exception

3.1 Follow exceptions of Accept/Reject trade

1 Connection lost

1.1 Continue when connects to internet


************************************************************************************************************


**Use Case Number**: 4.05, 4.11

**Use Case**: Edit Trade

**Participating Actors**: Borrower, Owner

**Goal**: Edit the trade

**Trigger**: User wants to edit the trade

**Precondition**: Trade involves user as an owner or a borrower

**Postcondition**: Edit the trade details, and then the trade details get updated

**Basic Flow**:

1. System displays Current Trade activity

2. User can click on the friend's name field

3. System pops up a window asking if the user wants to trade with another friend

4. User clicks on the View Items button

5. Systems goes to the Items to Trade activity

6. User follow the similar procedure as making a trade

7. System updates the trade details, trade is now considered current and in-progress 

**Exceptions**:

1 Connection lost

1.1 Perform same procedure as is Offline Behaviour

6 One user edits the trade details while the other user deletes the trade

6.1 Notify editing user that the trade was cancelled


************************************************************************************************************


**Use Case Number**: 4.06

**Use Case**: Delete Trade

**Participating Actors**: Borrower

**Goal**: Cancel the trade

**Trigger**: User does not want to make a trade anymore

**Precondition**: Trade involves user as an owner or a borrower

**Postcondition**: Trade cancelled

**Basic Flow**:

1. In Current Trade activity, user can click Delete button to delete the trade

2. System shows a pop up window where user can confirm the deletion

3. User confirms the deletion

4. System deletes the trade, notify the other person about the deletion

**Exceptions**:

1 Connection Lost

1.1 Perform same procedure as in Offline Behaviour

3 One user deletes the trade while the other user accepts/declines/edits the trade

3.1 Notify both trade users that the trade has been cancelled


************************************************************************************************************


**Use Case Number**: 4.07

**Use Case**: Sending and email

**Participating Actors**: Owner

**Goal**: Both owner and borrower get an email about the trade details. Owner can comment on how to proceed the trade

**Trigger**: Trade is accepted by the owner

**Precondition**: Trade is accepted by the owner. Every user has an email address

**Postcondition**: Both owner and borrower get an email about the trade details

**Basic Flow**: 

1. User click the confirm button on the Current Trade activity

2. System shows a pop up window that informs the user that the email will be sent to both parties, and then opens an email app

3. User can type their comments about the current trade they have and send an email

**Exceptions**:

1 Connection lost

1.1 Continue when connects to internet

2 User has not set up their email account yet

2.1 Prompt user to add Email details


************************************************************************************************************


**Use Case Number**: 4.08, 4.12

**Use Case**: Browse History

**Participating Actors**: Borrower, Owner

**Goal**: View the trades history that involves me

**Trigger**: User wants to view their past or current in-progress trade history. User pressed the My past trade button or My Current Trades button

**Precondition**: At least one trade involves the user either as an owner or a borrower

**Postcondition**: System displays all past and current trades details

**Basic Flow**: 

1. User enters the Trade Manager activity from the home activity

2. System directs user to the Trade Manager activity

3. User can press the My Current Trade button if they want to view the current trade activity

4. System directs user to the MY Current Trade activity and displays the current trade list

5. User can press the My Past Trade button (inside the Trade Manager activity) if they want to view the past trade activity

6. System directs user to the My Past Trade activity and displays the history

**Exceptions**:

1 No trade was made before

1.1 Display a message that says "No Trades Yet"

1 No trade involved user as either a borrower or an owner

1.1 Display a message that says "No Trades Yet"


************************************************************************************************************


**Use Case Number**: 4.09

**Use Case**: Browse History Advanced

**Participating Actors**: Borrower, Owner

**Goal**: View the trade history that separated into my trade offers and trades that offered to me 

**Trigger**: User wants to view their past trade history and presses My past trade button or My Current Trades button

**Precondition**: Trade was made before

**Postcondition**: System displays all past and current trades details

**Basic Flow**:

1. User enters the Trade Manager activity from the home activity 

2. System directs user to the Trade Manager activity

3. User can press the My Current Trade button if they want to view the current trade activity 

4. System directs user to the MY Current Trade activity and displays the current trade list

5. User can select View My Offer to view their offers 

6. System displays the current trade list where the user offers a trade 

7. User can select View Trades Offered to Me 

8. System displays the current trade list where trades are offered to the user 

9. User can press the My Past Trade button (inside the Trade Manager activity) if they want to view the past trade activity 

10. System directs user to the My Past Trade activity and displays the history 

11. User can press the View My Offer button to view their offers 

12. System displays the past trade list where the trades were offered by the user

13. User can press the View Trades Offered to Me to see the incoming trades in the past

14. System displays the past trade list where the trades were offered to the user

**Exceptions**:

1 No trade was made before 

1.1 Display a message that says "No Trades Yet"

8 No trades that involves me as a borrower 

8.1 Display a message that says "No Trades Yet"

10 No trades that involves me as an owner 

10.1 Display a message that says "No Trades Yet"

12 No trades that involves me as a borrower 

12.1 Display a message that says "No Trades Yet"

14 No trades that involves me as an owner

14.1 Display a message that says "No Trades Yet"

************************************************************************************************************


**Use Case Number**: 4.10

**Use Case**: Complete Borrowing

**Participating Actors**: Borrower, Owner

**Goal**: Owner completes borrowing

**Trigger**: Owner presses "complete" button on trade page of item

**Precondition**: Owner receives item from Borrower

**Postcondition**: System completes trade

**Basic Flow**: 

1. User enters the Trade Manager activity from the home activity

2. System directs user to the Trade Manager activity

3. User can press the My Current Trade button if they want to view the current trade activity

4. System directs user to the MY Current Trade activity and displays the current trade list

5. User selects item from current trade list

6. User selects "complete" button from item page

**Exceptions**:

N/A


************************************************************************************************************


**Use Case Number**: 4.11

**Use Case**: Current and in-progress trade

**Participating Actors**: Borrower, Owner

**Goal**: Item is borrowed

**Trigger**: Owner accepts the trade and the item is borrowed

**Precondition**: Owner accepts the trade and trade is in progress

**Postcondition**: Trade is considered current and in progress

**Exception**: N/A


************************************************************************************************************

**Use Case Number**: 4.12

**Use Case**: Browse in-progress trades and complete trades

**Participating Actors**: Borrower, Owner

**Goal**: Shows a lists of in-progress trade and complete trades

**Trigger**: User wants to view their past trade history and presses My past trade button or My Current Trades button

**Precondition**: Trade was made before

**Postcondition**: System displays all past and current trades details

**Exception**: N/A

************************************************************************************************************