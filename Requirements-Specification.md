***
## 1. List all tasks
`Participators:` user

`Goal:` user sees a list of all the tasks

`Trigger:` user goes to tasks list page

`Precondition:` user is logged in

`Postcondition:` the tasks are listed in order

`Basic flow:` 
1. User arrives at tasks list page
2. System retrieves a list of all the tasks with basic information from database
3. System lists all tasks in order

`Exceptions:`
* 3 If there are no tasks, display a message saying no tasks

***

## 2. Search for task

`Participators:` user

`Goal:` user sees a list of all the tasks that fulfill the search condition

`Trigger:` user provides search conditions and selects search

`Precondition:` user is at the all task list page

`Postcondition:` the tasks fulfilling the search condition are listed in order

`Basic flow:` 
1. User enters search conditions and selects search
2. System retrieves a list tasks with basic information that fulfill the search condition from database
3. System lists all tasks in order

`Exceptions:`
* 3 If there are no tasks fulfilling search condition, display a message saying so

***

## 3. Add task

`Participators:` task requester

`Goal:` advertise task to bidders

`Trigger:` task requester taps 'add task' button

`Precondition:` no precondition

`Postcondition:` On success, the described task is advertised to bidders to bid on

`Basic flow:`
1. Task requester taps 'add task' button.
2. System prompts task requester for details about task.
3. Task requester fills details appropriately.
3. Task requester finalizes advertisement.
4. System adds the task to its database to display to bidders with initial status: requested.

`Exceptions:`
* If title is not filled out, throw an error, require the requester to fill out title.
* If the description is not filled out, throw an error, require the requester to fill out the description.

***

## 4. Delete task

`Participators:` Task requester

`Goal:` Delete task

`Trigger:` Task requester clicks delete button

`Precondition:` Task exists, task is not assigned

`Postcondition:` Task owned by the task requester is deleted

`Basic flow:`
1. Task requester clicks delete button on task they own
2. System prompts task requester asking if they're sure
3. System deletes task from database

`Exceptions:`
* 1 If task is currently assigned then prompt saying task cannot be deleted
* 2 If task requester clicks 'cancel' task is not deleted

***

## 5. Edit tasks

`Participators:` Task requester

`Goal:` Change/edit task owned by requester

`Trigger:` Task requester taps 'edit task' button

`Precondition:` Task is not assigned

`Postcondition:` Task owned by requester is updated

`Basic flow:`
1. Task requester taps 'edit task'
2. System directs task requester to a new page with info to edit
2. Task requester changes info related to the task
3. Task requester finalizes updates
4. System updates the corresponding record in the database

`Exceptions:`
* Task requester clicks 'cancel', system should not apply any changes made
* Task requester tries to uploads a photo larger than 65536 bytes, system should throw an error and not allow the upload
* 1 If task is currently assigned then task cannot be edited

***

## . View user's own tasks

`Participators:` user

`Goal:` user sees all tasks posted by user and the tasks the user is working on

`Trigger:` user selects to view tasks in user's profile

`Precondition:` user is logged in, user is at user's profile page

`Postcondition:` user is directed to a page with lists that contain user's tasks

`Basic flow:`
1. user selects to view tasks at user's profile
2. user is directed to a page with lists that contain user's tasks

`Exceptions:`
* 2 if user does no own any tasks then display a message saying no tasks

***

## 15. User login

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
* 5 If there is no account with the provided login information
* 5.1 System displays an error
* 5.2 System stays at login page 

***

## 14. Create new profile

`Participators:` User

`Goal:` Create new profile

`Trigger:` User clicks 'Sign Up' button

`Precondition:` No precondition

`Postcondition:` Profile is created

`Basic flow:`
1. User taps 'Sign Up'
2. System directs user to a page to fill out info
3. User fills in info 
4. System creates new profile in database
5. System logs user in

`Exceptions:`
* 4 If user does not fill out all required info
* 4.1 System throws an error telling the user to fill out required info
* 4 If user inserts unallowed characters/too many characters in text boxes
* 4.2 System throws an error telling user to make changes

***

## 13. Edit profile

`Participators:` Task Providers and Task Requesters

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
* 5 If some fields are incorrectly filled
* 5.1 An error message is displayed


***

## 12. View other profiles

`Participators:` User, target user

`Goal:` User sees target user's profile details

`Trigger:` User selects to view target user's profile

`Precondition:` Target user's profile exists

`Postcondition:` User is directed to target user's profile page

`Basic flow:`
1. User selects to view target user's profile
2. User is directed to target user's profile page

`Exceptions:`
* If target user's account no longer exists, raise an error saying so

***

## 17. Bid on task

`Participators:` Task provider

`Goal:` A new bid is added to task under task provider's name

`Trigger:` Task provider clicks on the 'bid' button in one of the task

`Precondition:` The task status is requested or bidded

`Postcondition:` Bid has been placed on the task

`Basic flow:`
1. Task provider taps 'bid' on a task
2. System prompts task provider to place a bid and a comment
3. Task provider fills details appropriately
4. System places bid on task

`Exceptions:`
* 5. Task provider bids a negative value, system should throw an error telling them to change it

***

## 30. Attach photograph

`Participators:` Task Requester

`Goal:` Task Requester attaches one or more photographs to the details of the task

`Trigger:` Task Requester chooses to attach photographs when editing/creating their task

`Precondition:` Task Requester has added a task, Each photograph is under 65536 bytes in size

`Postcondition:` Photographs are attached to the task and can be viewed

`Basic flow:`
1. Task Requester selects the "Attach Photographs" option while editing their task
2. System shows all of the photographs that are stored in the Task Requester's images folder
3. Task Requester browses photographs and selects one or more to attach
4. System attaches the selected photographs and their thumbnails are displayed in the details of the task

`Exceptions:`
* 3. If any photograph is greater than or equal to 65536 bytes in size, compress photo to 65536 bytes
* 3. Requester can only attack 9 photos

***

## . View photograph

`Participators:` Requester or Provider

`Goal:` Task Requester or Task Provider can view full sized photographs

`Trigger:` Task Requester or Task Provider taps on a thumbnail for a photograph

`Precondition:` Task Requester or Task Provider are viewing all details for a given task, There is at least one photograph attached to the task

`Postcondition:` The full sized photograph is displayed

`Basic flow:`
1. Task Requester or Task Provider taps on a thumbnail for a photograph
2. The full sized photograph is displayed

`Exceptions:`
* ...
* ...

***

## . Add geolocation

`Participators:` Task Requester

`Goal:` Task Requester adds a location to the details of the task

`Trigger:` Task Requester chooses to add a location when editing their task

`Precondition:` Task Requester has added a task

`Postcondition:` The specified location is added to the details of the task

`Basic flow:`
1. Task Requester selects the "Add Location" option while editing their task
2. System displays a map centered on the Task Requester's current location
3. Task Requester scrolls through the map and selects a location
4. System adds a minimap centered around the selected location to the details of the task

`Exceptions:`
* ...
* ...

***

## 21. Accept bid

`Participators:` Task requester

`Goal:` Accept the bid of a task provider

`Trigger:` Task requester clicks accept bid button

`Precondition:` A task provider has a bid on the task requested

`Postcondition:` Close bidding on the task and change status of task to assigned

`Basic flow:`
1. Task requester clicks accept bid button
2. Close bidding
3. Change status of task to assigned

`Exceptions:`
* No exceptions possible

***

## 20. Notify bid accepted

`Participators:` Task provider

`Goal:` notify the task provider that their bid has been accepted by the task requester

`Trigger:` task requester accepts the task providers bid

`Precondition:` task provider has bid on the task

`Postcondition:` notification on the task provider's device that the bid has been accepted

`Basic flow:`
1. Task requester accepts task provider's bid
2. System sends notification to the task provider's device

`Exceptions:`
* 2 if task provider disables notifications then no notifications is sent do provider's device

***

## 22. Decline bid

`Participators:` Task requester

`Goal:` Decline bid of a task provider

`Trigger:` Task requester clicks decline bid button

`Precondition:` A task provider has a bid on the task requested

`Postcondition:` Kick the task provider out of bidding and delete bid

`Basic flow:`
1. Task provider clicks decline bid button
2. Delete bid/kick task provider

`Exceptions:`
* No exceptions possible

***

## . View bids on task

`Participators:` User

`Goal:` List all the bids on a task

`Trigger:` User selects to view a task

`Precondition:` Task exists

`Postcondition:` If possible, app lists the bids on a task in ascending order

`Basic flow:`
1. User clicks to view a task
2. System lists the bids on a task

`Exceptions:`
* 2 If no bids on the task
* 2.1 System displays 'no bids' message of some sort

***

## 28. Map of tasks

`Participators:` Task Provider (Primary)

`Goal:` Task providers finds nearby tasks

`Trigger:` User presses on a map/nearby tasks button

`Precondition:` User has location services enabled on their device or has knowledge of their current location

`Postcondition:` User is greeted with a 5km map of their area and nearby tasks they can bid on

`Basic flow:`
1. Task provider clicks Map/Nearby tasks button
2. System obtains the users location and displays an interactive map with all nearby tasks

`Exceptions:`
* 2 If location can not be obtained from Task Provider’s device
* 2.1 System prompts user to enter their current location

***

## 19. View my bids

`Participators:` User

`Goal:` User sees their bids on tasks

`Trigger:` User selects to view their bids 

`Precondition:` None

`Postcondition:` User is directed to a page with a list with user's bids on tasks

`Basic flow:`
1. User selects to view their bids 
2. User is directed to a page with a list with user's bids on tasks

`Exceptions:`
* If user does not have any bids then display a message saying so

***

## 7. View my assigned tasks

`Participators: task provider`

`Goal: display a list of tasks assigned to this task provider`

`Trigger: task provider taps 'view my tasks' button`

`Precondition: task provider logged in`

`Postcondition: list of currently assigned tasks displayed to the task provider`

`Basic flow:`
1. task provider taps 'view my assigned tasks'
2. system provides a list of tasks that are assigned to this task provider

`Exceptions:`
* 1. task provider has no assigned tasks
* 1.1 system displays no assigned tasks

***

## 22. View geolocation details of a task

`Participators:` Task Requester, Task Provider

`Goal:` Task Requester or Task Provider can view a task location details on a full sized map

`Trigger:` Task Requester or Task Provider taps on the minimap 

`Precondition:` Task Requester or Task Provider are viewing all details for a given task, There is a geolocation added to the task

`Postcondition:` A full sized map with a pin dropped at the task location is displayed

`Basic flow:`
1. Task Requester or Task Provider taps on the minimap
2. System retrieves location details about task
3. System displays full sized map 

`Exceptions:`
* 1 if there is no location details about a task then no minimap is displayed
* 3 if user has location services on then also have an indicator of the user's location

***

## . Task Completed

`Participators:` Task Requester

`Goal:` Task Requester can mark a task as complete when the task provider is finished with the task

`Trigger:` Mark as complete button is clicked

`Precondition:` Task requester must currently have an incomplete task that they requested

`Postcondition:` Incomplete task is marked as completed

`Basic flow:`
1. Task Requester navigates to their open 
2. ...
3. ...

`Exceptions:`
* ...
* ...

***

## 25. Task Incomplete

`Participators:`

`Goal:`

`Trigger:`

`Precondition:`

`Postcondition:`

`Basic flow:`
1. ...
2. ...
3. ...

`Exceptions:`
* ...
* ...

***
