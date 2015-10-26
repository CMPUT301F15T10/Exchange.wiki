[Photo Configuration TEST CASE](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/ConfigTest.java)  
[Profile TEST CASE](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/ProfileTest.java)



**Use Case Name:** Owner Configures Photo Download Options (10.01)

**Participating Actor:** User

**Goal:** As a user, I should be able to specify if I download images or not.

**Trigger:** Click on checkbox in configuration page

**Preconditions:** Previous configuration (of whether or not to download images) is known 

**Post-condition:** New configuration is Stored and attributed to User's Configuration

**Basic Flow of Events:**

1. Owner navigates to configuration page

2. Settings appear

3. User clicks on checkbox

4. Setting is opposite of what it was before

5. User presses back to save settings



**Exceptions:**

4 Setting is unable to be set

4.1 Display Error Message

**Constraints:**

n/a

***

**Use Case Name:** User Edits Profile (10.02)

**Participating Actor:** User, System

**Goal:** As a user, I should be to edit my profile (Name, Phone, Location).

**Trigger:** Edit profile button is pressed

**Preconditions:** Profile exists and information is known

**Post-condition:** Profile information is Stored and attributed to Owner's Profile

**Basic Flow of Events:**

1. User navigates to profile page

2. User clicks on Name, Phone, or Location
  
3. System Returns a Prompt, asking for new Name, Phone, or Location  

4. User Enters Information and presses OK

5. Data is Stored in the User's Profile



**Exceptions:**

1. Invalid format for entry 

1.1 Prompt user to Correct input

**Constraints:**

1. Profile exists