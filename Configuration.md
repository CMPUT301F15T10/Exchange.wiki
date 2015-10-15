**US10.01.01**
***
_Use Case Name_: `configPhotoDownload`

_Participating Actor:_ `User`

_Goal:_ `As a user, I should be able to specify if I download images or not.`

_Trigger:_ `Click on checkbox in configuration page`

_Preconditions:_` Previous configuration (of whether or not to download images) is known `

_Post-condition:_` New configuration is Stored and attributed to User's Configuration `

_Basic Flow of Events:_

        1. Owner navigates to configuration page

        2. Settings appear

        3. User clicks on checkbox

        4. Setting is opposite of what it was before

        5. User presses back to save settings

_Exceptions:_` n/a`

_Constraints:_ `n/a`

_Test Cases:_
[Click Here](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/ConfigTest.java)

***
**US10.02.01**
***
_Use Case Name_: `editProfile`

_Participating Actor:_ `User, System`

_Goal:_ `As a user, I should be to edit my profile (Name, Phone, Location).`

_Trigger:_ `Edit profile button is pressed`

_Preconditions:_ `Profile exists and information is known`

_Post-condition:_`Profile information is Stored and attributed to Owner's Profile`

_Basic Flow of Events:_

        1. User navigates to profile page

        2. User clicks on Name, Phone, or Location
  
        3. System Returns a Prompt, asking for new Name, Phone, or Location  

        4. User Enters Information and presses OK

        5. Data is Stored in the User's Profile

_Exceptions:_

       1. Invalid format for entry 

_Constraints:_ `Profile exists`

_Test Cases:_
[Click Here](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/ProfileTest.java)