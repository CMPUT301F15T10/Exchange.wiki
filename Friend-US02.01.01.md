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