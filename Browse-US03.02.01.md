**Use Case**: "SetInventoryBrowseable"

**Participating Actors**: owner

**Goal**: As an owner, any of my publicly shared items will be browseable / searchable by my friends.

**Trigger**: owner click on the option button "browseable"

**Precondition**: owner has an item which is not clear if it is browseable

**Postcondition**: an item is edited if it is browseable


**Basic Flow**:

1. owner click "view my Inventory" button in the main page

2. system shown the list of your inventory

3. owner long click the one item in the inventory

4. system prompt an option and ask what you want for this item

5  owner choose the edit item option

6. owner click the browseable option bar

9 owner choose if it is browseable 


**Exceptions**:

1.there are no inventory of your own

6. the "browseable" property is already selected

test case for US.01.03.01[Link to JAVA](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/BrowseTest.java)