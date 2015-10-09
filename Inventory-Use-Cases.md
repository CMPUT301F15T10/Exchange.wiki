Test Cases: https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/InventoryTest.java

***

USE CASE **Owner Views Inventory**

Main actors: Owner

Goal: Retrieve a List of Items (Books) in the Inventory

Precondition: User Has an Inventory that Contains Items

Postcondition: The User's Inventory is Returned

Basic Flow:

* Owner prompts System to View Inventory
* System Returns a View containing the Owner's Inventory.

-----------------------------------------------


USE CASE **Owner Adds Item**

Main actors: Owner

Goal: Maintain and store an ITEM to an INVENTORY

Precondition: Inventory Item data is known

Postcondition: Inventory Item is Stored and attributed to Owner's Inventory

Basic Flow:

* User prompts System to Add or Edit an Item
* System Returns a Prompt, asking for Name, Quantity, Quality, And Category
* User Enters Information
* Data is Stored in the User's Inventory

-----------------------------------------
USE CASE **Owner Removes Items**

Main actors: Owner

Goal: Remove an ITEM from an INVENTORY

Precondition: Inventory Item data is known

Postcondition: Inventory Item is Removed and attributed to Owner's Inventory

Basic Flow:

1) User prompts System to Remove an Item

2) System Returns a Prompt, Asking if the User is Sure

3) User Selects Yes

   3.1) Data is deleted from the User's Inventory

3) User Selects No

   3.2) Data Prompt is removed and Data is NOT removed.

----------------------------------------------------
USE CASE **Owner Updates Item**

Main actors: Owner, System

Goal: Maintain an ITEM in an INVENTORY

Precondition: Inventory Item data is known

Postcondition: Inventory Item is Stored and attributed to Owner's Inventory

Basic Flow:

* User prompts System to Add or Edit and Item
* System Returns a Prompt, asking for Name, Quantity, Quality, And Category
* User Enters Information
* Data is Stored in the User's Inventory

----------------------------------------------------
