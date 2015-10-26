###[Test Cases](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/BrowseTest.java)

***

**Use Case**: "Owner Searches a Friend's Inventory" (3.01)

**Participating Actors**: Borrower

**Goal**: search the inventories of my friends

**Trigger**: User click on the view inventories option of a friend.

**Precondition**: user get a list of friend

**Postcondition**: user's friend's inventory list is shown.

**Basic Flow**:

1. borrower click on the browse/search People button from the main page

2. find a specific person by search

3. borrower long click the name of a friend after you get the the list of friends

4. system prompt option button

5. borrower choose the view inventory option



**Exceptions**:

3. user have no fiends

3.1 Return Error Prompt.

3.2 Ask User to Add Friends

5. user's friends has no inventory

3.1 Return Error Prompt

3.2 Prompt user to pick another friend

5. all the inventory of friends are not visible

5.1 Return Error Prompt

5.2 Ask User to Pick a different friend

************************************************************************************************************

**Use Case**: "SearchFriendInventoryByCategory" (3.02)

**Participating Actors**: Borrower

**Goal**: As an borrower, I want to search/browse the inventories of my friends by category.

**Trigger**: borrower choose the sort by option "category"

**Precondition**: borrower has a list of his friends' inventories.

**Postcondition**: borrower's friend's inventory list is shown by category now


**Basic Flow**:

1. borrower click on the browse/search People button from the main page

2. find a specific person by search

3. borrower long click the name of a friend after you get the the list of friends

4. system prompt option button

5. borrower choose the view inventory option

6. borrower click the the "search by" option button

7. borrower choose the category option



**Exceptions**:

5. there are no inventory for this friend

5.1 Show Error Prompt

5.2 Prompt user to pick another friend

7. no category you could choose

5.1 Display results as "Default"

7. no matched category

7.2 Show Error

7.3 Prompt user to select a different category 

7. no inventory for one category

7.4 Show Error

7.5 Prompt user to pick a different catagory

************************************************************************************************
**Use Case**: "SearchFriendInventoryByText" (3.03)

**Participating Actors**: Borrower

**Goal**: As an borrower, I want to search/browse the inventories of my friends by category.

**Trigger**: borrower choose the sort by option "text"

**Precondition**: borrower has a list of his friends' inventories.

**Postcondition**: borrower's friend's inventory list is shown matched to a specific text


**Basic Flow**:

1. borrower click on the browse/search People button from the main page

2. find a specific person by search

3. borrower long click the name of a friend after you get the the list of friends

4. system prompt option button

4. borrower choose the view inventory option

6. borrower click the the "search by" option button

7. borrower choose the text option

8. system prompt a text-in bar

9. borrower insert the text he want to search by

10. system shown a list matched the text



**Exceptions**:

4.there are no inventory for this friend

9. the text is not matched

9.1 system prompt an message and prompt a new text-in bar

*********************************************************************************

**Use Case**: "SetInventoryBrowseable" (3.04)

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

5.  owner choose the edit item option

6. owner click the browseable option bar

7. owner choose if it is browseable 


**Exceptions**:

1.there are no inventory of your own

6. the "browseable" property is already selected
