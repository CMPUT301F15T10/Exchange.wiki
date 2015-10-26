###[Test Cases](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/OfflineBehaviourTest.java)

*** 


**Use Case**: Add Inventory Item offline (9.01)

**Participating Actors**: User

**Goal**: Add Inventory items offline and the app automatically pushes changes once it gets online

**Trigger**: User wants to add items or view them but his phone doesnt have internet connectivity

**Precondition**: No Internet Connection

**Postcondition**: Inventory changes will be updated immediately locally and the changes will be pushed once connected to the internet. If successful, the app will show a "success" dialog box.

**Basic Flow**:

1 User opens app.

2 App displays first page which is login Page

3 User inputs the login credentials and ID

4 App pops up a dialog box asking whether he/she wants to enter the app despite the lack of internet connectivity

5 User confirms and is granted offline access to the app

6 The rest of the steps are similar to steps taken for adding an item -> User Case:[Owner Adds Item](https://github.com/CMPUT301F15T10/Exchange/wiki/Inventory-Use-Cases) 

**Exceptions**:

3 Login Issues.

3.1 If login credentials do not match the saved local credentials, the user wont be granted access and will be shown failed login dialog box.

6 Phone memory Full Issues

6.1 Display Error message.

************************************************************************************************************

**Use Case**: Delete Inventory Item Offline (9.02)

**Participating Actors**: User

**Goal**: Delete Inventory items offline and the app automatically pushes changes once it gets online

**Trigger**: User wants to delete items or view them but his phone doesnt have internet connectivity

**Precondition**: No Internet Connection

**Postcondition**: Inventory changes will be updated immediately locally and the changes will be pushed once connected to the internet. If successful, the app will show a "success" dialog box.

**Basic Flow**:

1 User takes the same steps as in the case of "Add Inventory Item offline" to gain access and get inside Inventory page

2 Once Inside Inventory Page, the user follows the steps described at deleting items from inventory(https://github.com/CMPUT301F15T10/Exchange/wiki/US01.05.01)

**Exceptions**:

1) Login Issue

1.1 User Enters wrong username/password and is not granted access to the app.

************************************************************************************************************

**Use Case**: View Friend's Inventory Offline (9.03)

**Participating Actors**: User

**Goal**: User goes through one of the users' Inventory items offline that the user has once gone through. This is possible as the app caches those friends' inventories that the user previously visited.

**Trigger**: User wants to delete items or view them but his phone doesnt have internet connectivity

**Precondition**: The user must have visited that friend's inventory before

**Postcondition**: There are no changes once this case has been performed.

**Basic Flow**:

1 User takes the same steps as in the case of "Add Inventory Item offline" to gain access and gets inside Browse/Search Person's page.

2 There, the user can search or browse his/her friends

3 The names of the friends will show up on the scrolling list

4 User clicks on one of the friend's entry and a pop down menu appears containing options such as viewing that friend's inventory

5 User clicks on to that option of viewing friend's inventory and is taken to his/her friend's inventory page.

**Exceptions**:

3 User has no Friends

3.1 Display Error Message

3.2 Prompt user to add friends

5 Unable to access friend's inventory

5.1 Clicking on that option instead pops up a dialog box telling the user that the friend's inventory items have not been cached and thus is not viewable offline.

************************************************************************************************************

**Use Case**: Trade Offline (9.04)

**Participating Actors**: User

**Goal**: User create a trade request offline on the trade items viewable offline. Once online that trade request is pushed online and thus the other party gets to receive the offer.

**Trigger**: User wants to create trade request containing items but his phone doesnt have internet connectivity

**Precondition**: The user must have visited that friend's inventory before with whom he/she will trade with

**Postcondition**: A trade entity has been created having status "waiting to be uploaded" and once uploaded because of internet connectivity, the status changes to "sent".

**Basic Flow**:

1 User takes the same steps as in the case of "Add Inventory Item offline" to gain access and follows the standard procedure for initiating a trade request. ( see use case based on US04.01.01 from https://github.com/CMPUT301F15T10/Exchange/wiki/UC04-Trade-With-Friends)

**Exceptions**:

1) Unable to access friend's inventory

1.1 Similar Exception happens as in the case of viewing Friend's inventory offline.