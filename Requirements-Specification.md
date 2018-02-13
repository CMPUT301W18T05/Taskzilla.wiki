***
## 1. List all tasks
`Participators:` user

`Goal:` user sees a list of all the tasks

`Trigger:` user goes to tasks list page

`Precondition:` user is logged in

`Postcondition:` the tasks are listed in order

`Basic flow:` 
1. user arrives at tasks list page
2. system retrieves a list of all the tasks with basic information from database
3. app lists all tasks in order

`Exceptions:`
* 3 if there are no tasks, display a message saying no tasks

***
## 2. Search for task

`Participators:` user

`Goal:` user sees a list of all the tasks that fulfill the search condition

`Trigger:` user enters search conditions and selects search

`Precondition:` user is at the all task list page

`Postcondition:` the tasks fulfilling the search condition are listed in order

`Basic flow:` 
1. user enters search conditions and selects search
2. system retrieves a list tasks with basic information that fulfill the search condition from database
3. app lists all tasks in order

`Exceptions:`
* 3 if there are no tasks fulfilling search condition, display a message saying so


***

## 2. Add task

`Participators:` task requester

`Goal:` advertise task for bidders

`Trigger:` task requester taps 'add task' button

`Precondition:` no precondition

`Postcondition:` On success, the described task is advertised to bidders to bid on

`Basic flow:`
1. task requester taps 'add task' button.
2. system prompts task requester for details about task.
3. task requester fills details appropriately.
3. task requester finalizes advertisement.
4. system adds the task to its database to display to bidders with initial status: requested.

`Exceptions:`
* if title is not filled out, throw an error, require the requester to fill out title.
* if the description is not filled out, throw an error, require the requester to fill out the description.

***

## 3. View user's own tasks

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

## 4. Edit tasks

`Participators:` task requester

`Goal:` change/edit task owned by requester

`Trigger:` task requester taps 'edit task' button

`Precondition:` no precondition

`Postcondition:` task owned by requester is updated

`Basic flow:`
1. task requester taps 'edit task'
2. task requester changes info related to the task
3. task requester finalizes updates
4. system updates the corresponding record

`Exceptions:`
* task requester clicks 'cancel', system should not apply any changes made
* task requester tries to uploads a photo larger than 65536 bytes, system should throw an error and not allow the upload

***

## 5. Delete tasks

`Participators:` Task requester

`Goal:` Task deleted

`Trigger:` Task requester clicks delete button

`Precondition:` Task exists

`Postcondition:` Task owned by the task requester is deleted

`Basic flow:`
1. Task requester clicks delete button on task they own
2. System prompts task requester asking if they're sure
3. Task deleted

`Exceptions:`
* 2 If task requester clicks 'cancel'
* 2.1 Task is not deleted

***

## 6. Search for tasks

`Participators: Task provider`

`Goal: Look for task with given keywords`

`Trigger: Task provider taps search bar`

`Precondition: There exist tasks and the task provider knows what to search`

`Postcondition: On success, tasks are displayed`

`Basic flow: `
1. Task provider taps search bar
2. System prompts task provider to enter keywords
3. Task provider enters keywords
4. System presents tasks that contain the keywords

`Exceptions:`
* 4. No tasks with matching keywords, system displays an error and tells user to input new keywords

***

## 7. User login

`Participators:` Task Providers and Task Requesters

`Goal:` Let the user log into their account

`Trigger:` Login button is clicked

`Precondition:` User has an account created and knows their login info

`Postcondition:` User is logged into their account and their information loaded

`Basic flow:`
1. User clicks on the login button
2. System navigates the user to the login page
3. User fills out the fields with their credentials
4. User clicks a enter button confirming their info
5. System verifies the login credentials provided and logs the user into their account

`Exceptions:`
* 5 There is no account with the provided login information
* 5.1 System displays an error
* 5.2 System returns to step 2

***

## 8. Create new profile

`Participators:` User

`Goal:` Create profile for use in the app

`Trigger:` User clicks 'register' button

`Precondition:` No precondition

`Postcondition:` Profile is created

`Basic flow:`
1. User taps 'register'
2. System prompts user to insert info related to himself
3. User fills in info 
4. System adds profile to database

`Exceptions:`
* 4. User doesn't fill out all required info, system should throw an error telling them to fill it in
* 4. User inserts invalid characters/too many characters in text boxes, system should throw an error 
     telling them to make changes

***

## 9. Edit profile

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
5. System updates their profile with the new info provided

`Exceptions:`
* 5 Some fields are incorrectly filled
* 5.1 An error message is displayed


***

## 10. View other profiles

`Participators:` user, target user

`Goal:` user sees target user's profile details

`Trigger:` user selects to view target user's profile

`Precondition:` target user's profile exists

`Postcondition:` user is directed to target user's profile page

`Basic flow:`
1. user selects to view target user's profile
2. user is directed to target user's profile page

`Exceptions:`
* if target user's account no longer exists, raise an error saying so

***

## 11. Bid on task

`Participators:` Task provider

`Goal:` Bid on a task

`Trigger:` Task provider clicks on the 'bid' button in one of the task

`Precondition:` The task status is requested or bidded

`Postcondition:` Bid has been placed on the task

`Basic flow:`
1. Task provider selects a task
2. Task provider taps 'bid'
3. System prompts task provider to place a bid and a comment
4. Task provider fills details appropriately
5. System places bid on task

`Exceptions:`
* 5. Task provider bids a negative value, system should throw an error telling them to change it

***

## 12. Attach photograph

`Participators:` Task Requester

`Goal:` Task Requester attaches one or more photographs to the details of the task

`Trigger:` Task Requester chooses to attach one or more photographs when editing their task

`Precondition:` Task Requester has added a task, Each photograph is under 65536 bytes in size

`Postcondition:` One or more photographs are attached to the task and can be viewed

`Basic flow:`
1. Task Requester selects the "Attach Photographs" option while editing their task
2. System shows all of the photographs that are stored in the Task Requester's images folder
3. Task Requester browses photographs and selects one or more to attach
4. System attaches the selected photographs and their thumbnails are displayed in the details of the task

`Exceptions:`
* 3. If any photograph is greater than or equal to 65536 bytes in size, notify the Task Requester and return to step 2

***

## 13. View photograph

`Participators:` Task Requester, Task Provider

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

## 14. Add geolocation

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

## 15. Accept bid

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

## 16. My bid accepted

`Participators: Task provider`

`Goal: notify the task provider that his bid has been accepted by the task requester`

`Trigger: task requester accepts the task providers bid`

`Precondition: task provider has bid on the task; task provider has accepted the bid`

`Postcondition: notification on the task provider's device that the bid has been accepted`

`Basic flow:`
1. Notification is delivered to the task provider's device

`Exceptions:`
* No exceptions are possible

***

## 17. Decline bid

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

## 18. View bids on task

`Participators:` User

`Goal:` List all the bids on a task

`Trigger:` User selects to view a task

`Precondition:` Task exists

`Postcondition:` If possible, app lists the bids on a task in ascending order

`Basic flow:`
1. User clicks to view a task
2. App lists the bids on a task

`Exceptions:`
* 2 If no bids on the task
* 2.1 System displays 'no bids' message of some sort

***

## 19. Map of tasks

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

## 20. View my bids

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

## 21. View my assigned tasks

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

## 22. View geolocation

`Participators:` Task Requester, Task Provider

`Goal:` Task Requester or Task Provider can view a task location on a full sized map

`Trigger:` Task Requester or Task Provider taps on the minimap 

`Precondition:` Task Requester or Task Provider are viewing all details for a given task, There is a geolocation added to the task

`Postcondition:` A full sized map centered around the task location is displayed

`Basic flow:`
1. Task Requester or Task Provider taps on the minimap
2. The full sized map is displayed

`Exceptions:`
* ...
* ...

***

## 23. View map of tasks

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

## 24. Task Completed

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
