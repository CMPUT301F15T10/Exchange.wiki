[Link to test cases](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/Friendtest.java)

**USE CASE username**

**Main actors**: Owner

**Goal**: As an owner, I want to track people I know. Adding a textual username should be enough.

**Trigger**: create an account

**Precondition**: having an account

**Postcondition**: successfully attach a username to an account

**Basic Flow**:

1 User click "sign up" in login page

2 System jump to sign up activity

3 User Enters usernamen and other info and click "okay"

4 System creates a **PERSON** with a username

5 return to login page, ask for password

**Exception**
* user abort creation of account

*******************************************************************************

**USE CASE addFriend**

**Main actors**: Owner

**Goal**: Add **PERSON** as friends and form a list

**Trigger**: click on "add a friend" button

**Precondition**: Owner know the information

**Postcondition**: Target person is successfully added and displayed in friend list

**Basic Flow**:

1. User click "view/search person" button main page
2. System jumps to search activity and returns a Prompt, asking for Name, or ID.
3. User Enters Information, and click confirm
4. system display all members are founded
5. user click person entry
6. system ask if user want to add him/her as a friends
7. user confirms
8. person is added to friendslist

**Exception**
user aborts adding while searching

*******************************************************************************

**USE CASE removeFriend**

**Main actors**: Owner

**Goal**: remove a PERSON from list

**Trigger**: click on "delete" button

**Precondition**: PERSON is in your friend list

**Postcondition**: Target person is successfully removed from friend list

**Basic Flow**:

1. user click a person entry in viewperson activity
2. system pops up a option bar
3. user click "delete" button
4. System Returns a Prompt, asking to confirm
5. User confirms
6. System remove friends from friendlist and refresh screen

**Exception**:
User click "cancel" for promopt

*******************************************************************************

**USE CASE viewmyprofile**

**Main actors**: Owner

**Goal**: As an owner or borrower, I will have a profile where by my contact information and city are recorded.

**Trigger**: click on "view my profile" button

**Precondition**: login-ed with an valid account

**Postcondition**: my contact information and city displayed

**Basic Flow**:

1. user click a person entry in viewperson activity
2. system pops up option bar
3. user click "viewprofile"
4. System pops up a new activity
5. System display my contact information and city in new activity

*******************************************************************************

**USE CASE viewprofile**

**Main actors**: Owner

**Goal**: As an owner or borrower, I will be able to view the profile of anyone I know of including friends.

**Trigger**: click on "viewprofile" button

**Precondition**: PERSON is in your friend list

**Postcondition**: Target person's profile is successfully displayed

**Basic Flow**: 

1. user click a person entry in viewperson activity
2. system pops up option bar
3. user click "viewprofile"
4. System pops up a new activity
5. System display my contact information and city in new activity
