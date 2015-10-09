**US06.01.01**
***
_Use Case Name_: `AttachPhotos`

_Participating Actor:_ `Owner`

_Goal:_ `As an owner, I want to optionally attach photographs of items to the item. Photos are optional for items.`

_Trigger:_ `Click on item, pop down menu will appear, select "edit item" where they can choose to add/delete photos

_Preconditions:_` On page of item, item exists `

_Post-condition:_` Photo is now linked to item

_Basic Flow of Events:_

	1. Owner clicks to add photo

        1.2. Pop down menu appears

        1.3. owner selects 'edit item'

        1.4. owner selects 'add' 

	2. System prompts owner to select a photo to upload

	3. Owner selects photo, submits it

	4. System attaches photo to item



_Exceptions:_

 	    2. User selects something that is not a photo or correct format
  

_Constraints:_ 

`	1. User uploads image in correct format
`

_Test Code:_
 
`// testing case US06.01.01`

`// goal: attach photo to items`

`public void testAttachPhoto() {`

	ItemList item = new ItemList;
	item.add(photo); // in build, call testImageSize() here
	assertSame(item.getPhoto(), photo);

`}`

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

***
**US06.03.01**
***
_Use Case Name:_ DeletePhoto

_Participating Actor:_ `Owner`

_Goal_: ` As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.`

_Trigger_: `Owner clicks on to item, a pop up menu appears, selects edit item where they can add/delete photo`

_Preconditions_: `Image exists, on page of image`

_Post-condition:_ `Photo is removed, no longer attached to item `

Basic Flow of Events:

	`1. Owner clicks on to item

         1.1 A pop up menu appears

         1.2 Select edit item, "delete" photo`

	`2. System asks user to confirm`

	`3. Owner confirms`

	`4. System removes image`

_Exceptions:_

	`2. Owner decides they don’t want to remove image`

_Constraints:_

	`1. Image exists `

_Test Code:_

`// testing case US06.03.01`

`// goal: Delete photo`

`public void testDeletePhoto() {`

	ItemList item = new ItemList;
	item.delete(photo);
	assertThat(item.getPhoto(), false);
`}`



***
**US06.04.01**
***
_Use Case Name_: `ImageSize`

_Participating Actor_: `Sysyadmin`

_Goal_: `As a sysadmin, I want each receipt image file to be under 65536 bytes in size.`

_Trigger_: `N/A`

_Preconditions:_ `Space on server for images of size 65536 bytes`

_Post-condition:_ `Image is under 65536 bytes`

_Basic Flow of Events: _

	1. Sysadmin puts in requirements for image size

	2. System verifies each image uploaded is under the size

_Exceptions:_ 

	2. Image is greater than specified size

_Constraints_:
 
        1. Image must be under 65536 bytes

_Test Code:_

`// testing case US06.04.01`

`// goal: Image file less than 65536 bytes`

`public void testImageSize() {`
	
	final int MAXSIZE = 65536;
	ItemList item = new ItemList;
	item.add(photo);
	assert(item.imageSize <= MAXSIZE - 1);
	
`}`


***
**US06.05.01**
***
_Use Case Name:_ 'PhotoDownloads`

_Participating Actor:_ `Borrower`

_Goal_: `As a borrower, I want to enable or disable photograph downloads.`

_Trigger_: `On home page, select options, select configuration page, check box verifying wish to download photographs`

_Preconditions_: 'Must start on home page'

_Post-condition:_ ` App will either download or not download photographs `

_Basic Flow of Events:_

	1. On home page 

        1.1 select options

        1.2 select configuration

        1.3 Select box verrifying wish to download image 

	2. System prompts for confirmation of downloading photographs

	3. User confirms

	4. System now downloads photographs 

_Exceptions:_

	N/A


_Constraints:_
 N/A
