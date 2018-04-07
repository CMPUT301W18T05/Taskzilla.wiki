***
# Task Management

## 1. List all tasks

`Participators:` User

`Goal:` User sees a list of all the tasks

`Trigger:` User goes to tasks list page

`Precondition:` 

`Postcondition:` The tasks are listed in order

`Basic flow:` 
1. User navigates to tasks list page
2. System retrieves a list of all the tasks with basic information from database
3. System lists all tasks in order

`Exceptions:`

3. If there are no tasks <br></br>
3.1 Display a message saying no tasks

***

## 2. Search for task

**US 04.01.01: As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.**

**US 04.02.01: As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).**

`Participators:` User

`Goal:` User sees a list of all the tasks that fulfill the search condition

`Trigger:` User provides search conditions and selects search

`Precondition:` User is at the all task list page

`Postcondition:` The tasks fulfilling the search condition are listed in order

`Basic flow:` 
1. User enters search conditions and selects search
2. System retrieves a list tasks with basic information that fulfill the search condition from database
3. System lists all tasks in order

`Exceptions:`

3. If there are no tasks fulfilling search condition <br></br>
3.1 Display a message saying so

***

## 3. Add task

**US 01.01.01: As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.**

**US 01.01.02: As a task requester, I want the maximum length of the task title to be at least 30 characters.**

**US 01.01.03: As a task requester, I want the maximum length of the task description to be at least 300 characters.**

**US 10.01.01: As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.**

`Participators:` Requester

`Goal:` Advertise task to bidders

`Trigger:` Requester taps 'add task' button

`Precondition:`

`Postcondition:` On success, the described task is advertised to bidders to bid on

`Basic flow:`
1. Requester taps 'add task' button.
2. System prompts Requester for details about task.
3. Requester fills details appropriately.
4. Requester finalizes advertisement.
5. System adds the task to its database to display to bidders with initial status: requested.

`Exceptions:`

4. If any required fields are not filled out <br></br>
4.1 Throw an error <br></br>
4.2 Require the requester to fill out required fields

***

## 4. Delete task

**US 01.04.01: As a task requester, I want to delete a task of mine.**

`Participators:` Requester

`Goal:` Delete task

`Trigger:` Requester clicks delete button

`Precondition:` Task exists, task is not assigned

`Postcondition:` Task owned by the Requester is deleted

`Basic flow:`
1. Requester clicks delete button on task they own
2. System prompts Requester asking if they're sure
3. System deletes task from database

`Exceptions:`

1. If task is currently assigned <br></br>
1.1 Prompt saying task cannot be deleted

2. If Requester clicks 'cancel' <br></br>
2.1 Task is not deleted

***

## 5. Edit tasks

**US 01.03.01: As a task requester, I want to edit the details for any one of my tasks with status: requested.**

`Participators:` Requester

`Goal:` Change/edit task owned by requester

`Trigger:` Requester taps 'edit task' button

`Precondition:` Task is not assigned

`Postcondition:` Task owned by requester is updated

`Basic flow:`
1. Requester taps 'edit task'
2. System directs task requester to a new page with info to edit
3. Requester changes info related to the task
4. Requester finalizes updates
5. System updates the corresponding record in the database

`Exceptions:`

3. If Requester clicks 'cancel' <br></br>
3.1 System should not apply any changes made<br></br>
3.2 System directs Requester to the previous page 
3. If Requester tries to uploads a photo larger than 65536 bytes<br></br>
3.1 System should throw a message saying the photo will be compressed 
1. If task is currently assigned <br></br>
1.1 Then task cannot be edited

***

## 6. Change status of task

**US 02.02.01: As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.**

**US 05.06.01: ...setting its status to assigned...**

**US 07.01.01: As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.**

**US 07.02.01: As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.**

`Participators:` Provider or Requester

`Goal:` Change status of a task to requested/bidded/assigned/done when Provider, Requester changes something

`Trigger:` A Provider withdraws a bid when there are no other bidders, 
Provider bids on a status: requested task
Requester accepts a Provider's bid
Requester sets the task status to done
Requester declines a provider's bid

`Precondition:` 

`Postcondition:` Task status is changed

`Basic flow:`
1. Provider or Requester changes something that invokes a task status change
2. System changes task status appropriately

`Exceptions:`

1. If Requester changes task status from assigned to bidded or requested without first un-assigning the Provider <br></br>
1.1 Throw an error saying so

***

## 7. View my assigned tasks

**US 06.01.01: As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.**

`Participators:` Provider

`Goal:` Display a list of tasks assigned to Provider

`Trigger:` Provider taps 'view my assigned tasks' button

`Precondition:` Provider logged in

`Postcondition:` Provider directed to a page with a list of currently assigned tasks

`Basic flow:`
1. Provider taps 'view my assigned tasks'
2. System provides a list of tasks that are assigned to Provider

`Exceptions:`

2. If Provider has no assigned tasks <br></br>
2.1 System displays a message saying no assigned tasks
***

## 8. View my requested tasks

**US 01.02.01: As a task requester, I want to view a list of my tasks, with their titles and statuses.**

**US 05.04.01: As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.**

**US 06.02.01: As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.**

`Participators:` User

`Goal:` Display a list of tasks requested by User

`Trigger:` User taps 'view my requested tasks' button

`Precondition:` User is logged in

`Postcondition:` User is directed to a page with a list of currently requested tasks by the User

`Basic flow:`
1. User taps 'view my requested tasks'
2. System provides a list of tasks that are requested by User

`Exceptions:`

1. If User has no requested tasks <br></br>
1.1 System displays message saying no requested tasks

***

## 9. View selected task info

**US 02.01.01: As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).**

**US 05.05.01: As a task requester, I want to view the bids on one of my tasks.**

**US 09.02.01: As a task requester or provider, I want to view any attached photograph for a task.**

`Participators:` User 

`Goal:` User sees details of a task

`Trigger:` User selects to view more details of a task

`Precondition:` User can see the task preview 

`Postcondition:` System directs the user to another page with details of the task 

`Basic flow:`
1. User selects to view more details of a task
2. System retrieves task data from database 
3. System directs the user to another page with details of the task 

`Exceptions:`

***

## 10. View bids on task

`Participators:` User

`Goal:` List all the bids on a task

`Trigger:` User selects to view a task

`Precondition:` Task exists

`Postcondition:` System lists the bids on a task 

`Basic flow:`
1. User clicks to view a task
2. System lists the bids on a task

`Exceptions:`

If no bids on the task
System displays 'no bids' message of some sort

***

# User Profile Management

## 11. View other profiles

**US 03.03.01: As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.**

`Participators:` User, target user

`Goal:` User sees target user's profile details

`Trigger:` User selects to view target user's profile

`Precondition:` Target user's profile exists

`Postcondition:` User is directed to target user's profile page

`Basic flow:`
1. User selects to view target user's profile
2. System directs User to target user's profile page

`Exceptions:`

1. If target user's account no longer exists <br></br>
1.1 Throw an error saying so

***

## 12. Edit profile

**US 03.02.01: As a user, I want to edit the contact information in my profile.**

`Participators:` User

`Goal:` Let the user edit their profile info

`Trigger:` Edit profile button is clicked

`Precondition:` User must have an existing profile and be logged in

`Postcondition:` User’s profile info is edited

`Basic flow:`
1. User clicks on the edit profile button
2. System navigates the user the edit profile page
3. User edits the fields they wish to change
4. User clicks on a button to finalized their updates
5. System updates their profile with with database

`Exceptions:`

4. If some fields are incorrectly filled <br></br>
4.1 Throw a message saying they must fill each fields correctly

***

## 13. Create new profile

**US 03.01.01: As a user, I want a profile with a unique username and my contact information.**

**US 03.01.02:As a user, I want the maximum length of a username to be at least 8 characters.**

**US 03.01.03:As a user, I want the contact information to include an email address and a phone number.**

`Participators:` User

`Goal:` Create new profile

`Trigger:` User clicks 'Sign Up' button

`Precondition:` 

`Postcondition:` Profile is created

`Basic flow:`
1. User taps 'Sign Up'
2. System directs user to a page to fill out info
3. User fills in info 
4. User selects "Create Profile"
5. System creates new profile in database
6. System logs user in

`Exceptions:`

4. If user does not fill out all required info <br></br>
4.1 System throws a message telling the user to fill out required info
3. If user inserts unallowed characters/too many characters in text boxes <br></br>
3.1 System throws a message telling user to make changes

***

## 14. User login

**US 03.01.01: As a user, I want a profile with a unique username and my contact information.**

`Participators:` User

`Goal:` Let the user log into their account

`Trigger:` Login button is clicked

`Precondition:` User has an account, login info provided, user is at the main login page

`Postcondition:` User is logged in to their account and their information loaded

`Basic flow:`

1. User fills in login info
2. User clicks on the login button
3. System verifies user login info with database
4. System directs user to the main page

`Exceptions:`

2. If there is no account with the provided login information <br></br>
2.1 System displays an error <br></br>
2.2 System stays at login page 

***

##  15. View my profile

**US 03.03.01: As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.**

`Participators:` User

`Goal:` User is directed to their profile page

`Trigger:` User selects to view their profile

`Precondition:` User is logged in

`Postcondition:` System directs user to their profile page 

`Basic flow:`
1. User selects to view their profile
2. System retrieves details about user from database 
3. System directs user to a new page with user's profile details

`Exceptions:`

***

# Bid Management

## 16. Bid/rebid on task

**US 05.01.01: As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.**

`Participators:` Provider

`Goal:` A new bid is added to task under Provider's name

`Trigger:` Provider clicks on the 'bid' button in one of the task

`Precondition:` The task status is requested or bidded

`Postcondition:` Bid has been placed on the task

`Basic flow:`
1. Provider taps 'bid' on a task
2. System prompts Provider to place a bid and a comment
3. Provider fills details appropriately
4. System places bid on task

`Exceptions:`

3. If Provider bids a negative value <br></br>
3.1 System throw a message telling them to change it

***

## 17. View my bids

**US 05.02.01: As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.**

`Participators:` Provider

`Goal:` Provider sees their bids on tasks

`Trigger:` Provider selects to view their bids 

`Precondition:` 

`Postcondition:` Provider is directed to a page with a list with their bids on tasks

`Basic flow:`
1. Provider selects to view their bids 
2. System directs Provider is directed to a page with a list with their bids on tasks

`Exceptions:`

1. If user does not have any bids <br></br>
1.1 Display a message saying so

***

## 18. Notify bid accepted

**"Wow" Factor: Provider notified when their bid has been accepted by the requester.**

`Participators:` Provider

`Goal:` Notify the Provider that their bid has been accepted by the Requester

`Trigger:` Requester accepts the Providers bid

`Precondition:` Provider has bid on the task

`Postcondition:` Notification on the Provider's device that the bid has been accepted

`Basic flow:`
1. Requester accepts Provider's bid
2. System sends notification to the Provider's device

`Exceptions:`

2. If Provider disables notifications <br></br>
2.1 No notifications is sent to Provider's device

***

## 19. Accept bid on my task

**US 05.06.01: As a task requester, I want to accept a bid on one of my tasks, ..., and clearing any other bids on that task.**

`Participators:` Requester

`Goal:` Accept the bid of a Provider

`Trigger:` Requester clicks accept bid button

`Precondition:` A Provider has a bid on the Requested

`Postcondition:` Close bidding on the task and change status of task to assigned

`Basic flow:`
1. Requester clicks accept bid button
2. System prompts Requester to review details and verify if they are certain
3. System changes task status to assigned

`Exceptions:`

***

## 20. Decline bid on my task

**US 05.07.01: As a task requester, I want to decline a bid on one of my tasks.**

`Participators:` Requester

`Goal:` Decline bid of a Provider

`Trigger:` Requester clicks decline bid button

`Precondition:` A Provider has a bid on the Requested

`Postcondition:` Kick the Provider out of bidding and delete bid

`Basic flow:`
1. Provider clicks decline bid button
2. System deletes bid 

`Exceptions:`

2. If there are no other bidders <br></br>
2.1 The task status changes back to requested

***

# Photographs

## 21. Attach photograph

**US 09.01.01: As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.**

`Participators:` Requester

`Goal:` Requester attaches one or more photographs to the details of the task

`Trigger:` Requester chooses to attach photographs when editing/creating their task

`Precondition:` Requester is adding/editing a task 

`Postcondition:` Photographs are attached to the task details 

`Basic flow:`
1. Requester selects the "Attach Photographs" option while editing their task
2. System shows all of the photographs that are stored in the Requester's images folder
3. Requester browses photographs and selects one or more to attach
4. System attaches the selected photographs and their thumbnails are displayed in the details of the task

`Exceptions:`

4. If any photograph is greater than or equal to 65536 bytes in size <br></br>
4.1 Compress photo to 65536 bytes
3. If Requester tries to attach more than 9 photos <br></br>
3.1 Throw a message saying they cannot attach more than 9 photos

***

##  22. Compress incoming photos

**US 09.03.01: As a sys admin, I want each photograph to be under 65536 bytes in size.**

`Participators:` Requester 

`Goal:` Incoming photos greater than 65536 bytes are compressed to 65536 bytes

`Trigger:` Requester uploads photo with file size greater than 65536 bytes 

`Precondition:` Number of existing photos not greater than 9

`Postcondition:` Uploaded photo compressed to 65536 bytes and added to database 

`Basic flow:`
1. Requester tries to upload photo with file size greater than 65536 bytes
2. System compresses photo to 65536 bytes
3. System adds photo database under the appropriate task

`Exceptions:`

1. If the photo is under 65536 bytes 
1.1 Nothing happens

***

## 23. View photograph

**US 09.02.01: As a task requester or provider, I want to view any attached photograph for a task.**

`Participators:` Requester or Provider

`Goal:` Requester or Provider can view full sized photographs

`Trigger:` Requester or Provider taps on a thumbnail for a photograph

`Precondition:` Requester or Provider are viewing all details for a given task, There is at least one photograph attached to the task

`Postcondition:` The full sized photograph is displayed

`Basic flow:`
1. Requester or Provider taps on a thumbnail for a photograph
2. The full sized photograph is displayed

`Exceptions:`

***

# Geolocation and Maps

##  24. View map of tasks

**US 10.03.01: As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.**

`Participators:` Provider

`Goal:` Provider sees a map of nearby tasks

`Trigger:` Provider selects to view map of tasks

`Precondition:`

`Postcondition:` Provider is directed to a map with nearby tasks

`Basic flow:`
1. User selects to view map of tasks
2. System directs Provider to a new page with a map with nearby tasks pinned

`Exceptions:`

2. Only tasks within 5km of the Provider's current location is shown
2. If user has location services turned off
2.1 Throw a message telling them to turn it on


***

## 25. View geolocation details of a task

**US 10.01.01: As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.**

**US 10.02.01: As a task requester or provider, I want to view any geo location for a task, on a map.**

`Participators:` User

`Goal:` User can view a task location details on a full sized map

`Trigger:` User taps on the minimap 

`Precondition:` User are viewing details for a given task, there is geolocation details added to the task

`Postcondition:` A full sized map with a pin(s) dropped at the task location is displayed

`Basic flow:`
1. User taps on the minimap
2. System retrieves location details about task
3. System displays full sized map with pin(s) 

`Exceptions:`

1. If there is no location details about a task <br></br>
1.1 No minimap is displayed
3. If user has location services on then <br></br>
3.1 Also have an indicator of the user's location

***

## 26. Add geolocation
 
`Participators:` Requester

`Goal:` Requester adds a location to the details of the task

`Trigger:` Requester chooses to add a location detail when editing/creating their task

`Precondition:` Requester has added a task

`Postcondition:` The specified location is added to the details of the task

`Basic flow:`
1. Requester selects the "Add Location" option while editing their task
2. System displays a map centered on the Requester's current location
3. Requester scrolls through the map and selects a location
4. System adds a minimap centered around the selected location to the details of the task

`Exceptions:`

***

# Offline Management

##  27. Offline task management

**US 08.01.01: As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.**

`Participators:` User 

`Goal:` User can create/edit/delete/bid/accept bids and tasks while offline and once user is online the database is updated

`Trigger:` When user is offline and create/edit/delete/bid/accept bids and tasks and goes online

`Precondition:` the bids and tasks the user edits are valid and exists 

`Postcondition:` the tasks and bids the user edited are updated in the database 

`Basic flow:`
1. User is offline
2. User create/edit/delete/bid/accept bids and tasks
3. User goes online
4. System updates database with everything that was changed

`Exceptions:`

3. If user used some underhand edits while offline and tries to update the database <br></br>
3.1 then throw a warning

***

# Notifications

##  28. User notified when someone bids on their tasks

`Participators:` Task Requester

`Goal:` User is notified when someone else bids on their tasks

`Trigger:` When a task provider bids on your task

`Precondition:` Task exists

`Postcondition:` Task requester is notified of a bid on their task

`Basic flow:`
1. User is online
2. Another user bids on task
3. System sends notification to user

`Exceptions:`

***

##  29. User notified when bid is accepted/declined

`Participators:` Task Provider

`Goal:` User is notified when task requester accepts/declines bid

`Trigger:` When a task requester accepts/declines bid

`Precondition:` Task exists

`Postcondition:` Task Provider is notified if their bid was accepted/declined

`Basic flow:`
1. User is online
2. Task requester accepts/declines bid
3. System sends notification to user

`Exceptions:`

***

##  30. User notified when task bidded on is deleted

`Participators:` Task Provider

`Goal:` User is notified when task requester deletes their task

`Trigger:` When a task requester deletes task

`Precondition:` Task exists

`Postcondition:` Task provider is notified of their bid being cancelled and task deleted

`Basic flow:`
1. User is online
2. Task Requester deletes task
3. System sends notification to user

`Exceptions:`

***

# Wow Factors

## 31. Write Review for target user 

**"Wow" Factor: User able to rate and write a review for another after task done. Both a provider rating and a requester rating**

`Participators:` User

`Goal:` User creates a review for the target user 

`Trigger:` User selects to create a review for target user 

`Precondition:` 

`Postcondition:` A new review is added to the database under the user and target user's name

`Basic flow:`
1. User selects to create a review for target user 
2. System directs user to a new page where they can write a review for target user
3. User types in review data 
4. User selects confirm
5. System stores the review

`Exceptions:`

1. User can select if the review is for the target user as a Requester or Provider
4. If required fields are not filled out <br></br>
4.1 Throw a message telling the user to fill them out 

***

## 32. View reviews of target user 

**"Wow" Factor: A user is able to see another user's rating and reviews.**

`Participators:` User

`Goal:` User sees list of review for target user

`Trigger:` User selects to see reviews for target user 

`Precondition:`

`Postcondition:` User is directed to a page with a list of reviews for target user

`Basic flow:`
1. User selects to see details of review for target user 
2. System retrieves all reviews of target user from database
3. System directs user to a new page where they can see reviews of target user

`Exceptions:`

***

## 33. View my reviews

**"Wow" Factor: A user is able to view their own reviews.**

`Participators:` User

`Goal:` User sees a list of their own reviews

`Trigger:` User selects to see their own reviews 

`Precondition:` User is logged in

`Postcondition:`User is directed to a page with a list of their own reviews

`Basic flow:`
1. User selects to see their own reviews
2. System retrieves reviews from database 
3. System directs user to a new page where they can see their own reviews

`Exceptions:`

***

## 34. Color Wheel

"Wow" Factor: User can change the color of their app

`Participators:` User

`Goal:` Change theme of app

`Trigger:` Click on a button in the profile tab

`Precondition:` User exists in system

`Postcondition:` Users app theme is changed

`Basic flow:`
1. User clicks on button in profile fragment
2. System displays options to choose from
3. User selects change theme
4. System pops up a color palette
5. User chooses a color
6. System returns to profile tab with the theme of the app changed

`Exceptions:`

***







