
###[TEST CASES](https://github.com/CMPUT301F15T10/Exchange/blob/master/app/src/androidTest/java/cmput301f15t10/exchange/PhotographTest.java)


**Case Number 6.1**
***
**Use Case Name:** AttachPhotos

**Participating Actor:** Owner

**Goal:** As an owner, I want to optionally attach photographs of items to the item. Photos are optional for items.

**Trigger:** Click on item, pop down menu will appear, select "edit item" where they can choose to add/delete photos

**Preconditions:** On page of item, item exists 

**Post-condition:** Photo is now linked to item

**Basic Flow of Events:**

1. Owner clicks to add photo

 1.2. Pop down menu appears

 1.3. owner selects 'edit item'

 1.4. owner selects 'add' 

2. System prompts owner to select a photo to upload

3. Owner selects photo, submits it

4. System attaches photo to item



**Exceptions:**

2. Owner selects something that is not a photo or correct format

 2.1 System displays error

 2.2 System re-prompts Owner 
  

**Constraints:**

1. User uploads image in correct format



***
**Case Number 6.2**
***
**Use Case Name:** ViewPhoto

**Participating Actor:** Owner

**Goal:** As an owner, I want to view any attached photograph for an item.

**Trigger:** Click on photo to enlarge it

**Preconditions:** Photo exists, item exists

**Post-condition:** return to previous page

**Basic Flow of Events:** 

1. Owner clicks on thumbnail

2. System enlarges photo 

3. Owner clicks "back"

4. System closes image, returns to previous page

**Exceptions:** n/a

**Constraints:** Photo exists

***
**Case Number 6.3**
***
**Use Case Name:** DeletePhoto

**Participating Actor:** Owner

**Goal:** As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.

**Trigger:** Owner clicks on to item, a pop up menu appears, selects edit item where they can add/delete photo

**Preconditions:** Image exists, on page of image

**Post-condition:** Photo is removed, no longer attached to item 

**Basic Flow of Events:**

1. Owner clicks on to item

 1.1 A pop up menu appears

 1.2 Select edit item, "delete" photo

2. System asks user to confirm

3. Owner confirms

4. System removes image

**Exceptions:**

2. Owner decides they don’t want to remove image
 2.1 Owner clicks 'cancel,' 
 2.2 System takes Owner to previous screen

**Constraints:**

1. Image exists 



***
**Case Number 6.4**
***
**Use Case Name:** ImageSize

**Participating Actor:** Sysyadmin

**Goal:** As a sysadmin, I want each receipt image file to be under 65536 bytes in size.

**Trigger:** N/A

**Preconditions:** Space on server for images of size 65536 bytes

**Post-condition:** Image is under 65536 bytes

**Basic Flow of Events: **

1. Sysadmin puts in requirements for image size

2. System verifies each image uploaded is under the size

**Exceptions: **

2. Image is greater than specified size
 2.1 System shows error message 
 2.2 System prompts user for new image

**Constraints:**
 
1. Image must be under 65536 bytes

***
**Case Number 6.5**
***
**Use Case Name:** PhotoDownloads

**Participating Actor:** Borrower

**Goal:** As a borrower, I want to enable or disable photograph downloads.

**Trigger:** On home page, select options, select configuration page, check box verifying wish to download photographs

**Preconditions:** Must start on home page

**Post-condition:** App will either download or not download photographs 

**Basic Flow of Events:**

1. On home page 

 1.1 select options

 1.2 select configuration

 1.3 Select box verifying wish to download image 

2. System prompts for confirmation of downloading photographs

3. User confirms

4. System now downloads photographs 

**Exceptions:**

N/A

**Constraints:**
 N/A
