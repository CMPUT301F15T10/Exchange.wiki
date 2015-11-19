[Test Cases](https://github.com/CMPUT301F15T10/Exchange/blob/Chuck/app/src/androidTest/java/cmput301f15t10/exchange/InventoryTest.java)

***

**USE CASE** Owner Views Inventory (1.01)

**Main actors**: Owner

**Goal**: Retrieve a List of Items (Books) in the Inventory

**Precondition**: User Has an Inventory that Contains Items

**Postcondition**: The User's Inventory is Returned

**Basic Flow**:

1) Owner prompts System to View Inventory

2) System Returns a View containing the Owner's Inventory.

**Exceptions**:
1 User is not Authenticated

1.1 Display Error Dialog, redirect user to Login Activity

-----------------------------------------------


**USE CASE** Owner Adds Item (1.02)

**Main actors**: Owner

**Goal**: Maintain and store an ITEM to an INVENTORY

**Precondition**: Inventory Item data is known

**Postcondition**: Inventory Item is Stored and attributed to Owner's Inventory

**Basic Flow**:

1 User prompts System to Add or Edit an Item

2 System Returns a Prompt, asking for Name, Quantity, Quality, And Category

3 User Enters Information

4 Data is Stored in the User's Inventory

**Exceptions**:
3 User Does not Complete Prompt

3.1 Discard form data and throw popup dialog error

4 Error in storing data

4.1 Display error message

4.2 Prompt user to try Again.

-----------------------------------------
**USE CASE** Owner Removes Items (1.03)

**Main actors**: Owner

**Goal**: Remove an ITEM from an INVENTORY

**Precondition**: Inventory Item data is known

**Postcondition**: Inventory Item is Removed and attributed to Owner's Inventory

**Basic Flow**:

1) User prompts System to Remove an Item

2) System Returns a Prompt, Asking if the User is Sure

3) User Selects Yes

   3.1) Data is deleted from the User's Inventory

3) User Selects No

   3.2) Data Prompt is removed and Data is NOT removed.

**Exceptions**:
1 Item does not Exist

1.1 Display error popup

1.2 Prompt user to try again

3.1 Item removed error

3.1.1 display error popup

3.1.2 Prompt user to try again


----------------------------------------------------
**USE CASE** Owner Updates Item (1.04)

**Main actors**: Owner, System

**Goal**: Maintain an ITEM in an INVENTORY

**Precondition**: Inventory Item data is known

**Postcondition**: Inventory Item is Stored and attributed to Owner's Inventory

**Basic Flow**:

1 User prompts System to Add or Edit and Item

2 System Returns a Prompt, asking for Name, Quantity, Quality, And Category

3 User Enters Information

4 Data is Stored in the User's Inventory

**Exceptions**:

1 Item does not exist

1.1 Display Error message

1.2 Prompt User to try Again

3 User does not complete mandatory Information

3.1 Prompt user to try again

4 Item storage error

4.1 Display Error message

4.2 Prompt user to try again

----------------------------------------------------


**USE CASE** User Clones An Item (13.01)

**Main actors**: Owner

**Goal**: Maintain and store an ITEM to an INVENTORY after cloning an item

**Precondition**: Inventory Item data is known

**Postcondition**: Inventory Item is Stored and attributed to Owner's Inventory

**Basic Flow**:

1 User prompts System to Clone an item after navigating to desired item

2 System Returns a Prompt with Name, Quantity, Quality, And Category prefilled in

3 User modified Information if needed

4 Data is Stored in the User's Inventory

**Exceptions**:
3 User Does not Complete Prompt

3.1 Discard form data and throw popup dialog error

4 Error in storing data

4.1 Display error message

4.2 Prompt user to try Again.

-----------------------------------------