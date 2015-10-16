USE CASE: Owner Shares Item with Friend (4.01)

Main Actors: Owner, Friend

Goal: Copy and Inventory item to a second User's Inventory

Precondition: Owner has a Friend, Owner has an Item, Item is sharable

Post Condition: Owner and Friend both have copies of Item

Basic Flow:

* Owner Selects a Friend
* System returns Owner's Items
* Owner Selects Item
* Item is copied to Friend's inventory

Exception:

* Owner has no Friends
* System returns Error, Prompts to Add Friends

Exception:

* Owner has no Items
* System prompts User to Add Item

Exception:

* Item is not Sharable
* System prompts user to choose sharable Item

Include: Friend, Owner, ownerInventory, inventoryItem, Inventory