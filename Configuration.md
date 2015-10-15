**US10.01.01**
***
_Use Case Name_: `configPhotoDownload`

_Participating Actor:_ `User`

_Goal:_ `As a user, I should be able to specify if I download images or not.`

_Trigger:_ `Click on checkbox in configuration page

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
`[Click Here](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/ConfigTest.java)`

***
**US06.02.01**
***
_Use Case Name_: ViewPhoto

_Participating Actor:_ `Owner`

_Goal:_ `As an owner, I want to view any attached photograph for an item.`

_Trigger:_ `Click on photo to enlarge it`

_Preconditions:_ `Photo exists, item exists`

_Post-condition: _`return to previous page`

_Basic Flow of Events: _

	`1. Owner clicks on thumbnail`

	`2. System enlarges photo `

	`3. Owner clicks "back"`

	`4. System closes image, returns to previous page`

_Exceptions:_` n/a`

_Constraints:_ `Photo exists`