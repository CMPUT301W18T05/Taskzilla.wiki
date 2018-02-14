***
### Task management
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

## 6. Change status of task

`Participators:` Provider or Requester

`Goal:` Change status of a task to requested/bidded/assigned/done when Provider, Requester changes something

`Trigger:` A Provider withdraws a bid when there are no other bidders, 
* Provider bids on a status: requested task
* Requester accepts a Provider's bid
* Requester sets the task status to done
* Requester declines a provider's bid

`Precondition:` Nothing really

`Postcondition:` Task status is changed

`Basic flow:`
1. Provider or Requester changes something that invokes a task status change
2. System changes task status appropriately

`Exceptions:`
* nothing really

***

## 7. View my assigned tasks

`Participators:` Provider

`Goal:` Display a list of tasks assigned to Provider

`Trigger:` Provider taps 'view my assigned tasks' button

`Precondition:` Provider logged in

`Postcondition:` Provider directed to a page with a list of currently assigned tasks to the Provider

`Basic flow:`
1. Provider taps 'view my assigned tasks'
2. System provides a list of tasks that are assigned to Provider

`Exceptions:`
* 1. If Provider has no assigned tasks
* 1.1 System displays no assigned tasks

***

## 8. View my requested tasks

`Participators:` User

`Goal:` Display a list of tasks requested by User

`Trigger:` User taps 'view my requested tasks' button

`Precondition:` User is logged in

`Postcondition:` User is directed to a page with a list of currently requested tasks by the User

`Basic flow:`
1. User taps 'view my requested tasks'
2. System provides a list of tasks that are requested by User

`Exceptions:`
* If User has no requested tasks
* System displays message saying no requested tasks

***

## 9. View selected task info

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

##  10. Offline task management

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

## 11. Attach photograph

`Participators:` Requester

`Goal:` Task Requester attaches one or more photographs to the details of the task

`Trigger:` Task Requester chooses to attach photographs when editing/creating their task

`Precondition:` Task Requester is adding/editing a task 

`Postcondition:` Photographs are attached to the task details and can be viewed

`Basic flow:`
1. Task Requester selects the "Attach Photographs" option while editing their task
2. System shows all of the photographs that are stored in the Task Requester's images folder
3. Task Requester browses photographs and selects one or more to attach
4. System attaches the selected photographs and their thumbnails are displayed in the details of the task

`Exceptions:`
* 3. If any photograph is greater than or equal to 65536 bytes in size, compress photo to 65536 bytes
* 3. Requester can only attach 9 photos

***
### User profile management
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

##  16. View my profile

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
### Bid management
## 17. Bid/rebid on task

`Participators:` Provider

`Goal:` A new bid is added to task under task Provider's name

`Trigger:` Provider clicks on the 'bid' button in one of the task

`Precondition:` The task status is requested or bidded

`Postcondition:` Bid has been placed on the task

`Basic flow:`
1. Provider taps 'bid' on a task
2. System prompts Provider to place a bid and a comment
3. Provider fills details appropriately
4. System places bid on task

`Exceptions:`
* 5. Provider bids a negative value, system should throw an error telling them to change it

***

## 18. View my bids

`Participators:` Provider

`Goal:` Provider sees their bids on tasks

`Trigger:` Provider selects to view their bids 

`Precondition:` None

`Postcondition:` Provider is directed to a page with a list with their bids on tasks

`Basic flow:`
1. Provider selects to view their bids 
2. System directs Provider is directed to a page with a list with their bids on tasks

`Exceptions:`
* If user does not have any bids then display a message saying so

***

## 19. Notify bid accepted

`Participators:` Provider

`Goal:` Notify the Provider that their bid has been accepted by the Requester

`Trigger:` Requester accepts the Providers bid

`Precondition:` Provider has bid on the task

`Postcondition:` Notification on the Provider's device that the bid has been accepted

`Basic flow:`
1. Requester accepts Provider's bid
2. System sends notification to the Provider's device

`Exceptions:`
* 2 If Provider disables notifications then no notifications is sent to Provider's device

***

## 20. Accept bid on my task

`Participators:` Requester

`Goal:` Accept the bid of a Provider

`Trigger:` Requester clicks accept bid button

`Precondition:` A Provider has a bid on the task requested

`Postcondition:` Close bidding on the task and change status of task to assigned

`Basic flow:`
1. Task requester clicks accept bid button
2. System prompts Requester to review details and verify if they are certain
3. System changes task status to assigned

`Exceptions:`
* 

***

## 21. Decline bid on my task

`Participators:` Requester

`Goal:` Decline bid of a Provider

`Trigger:` Requester clicks decline bid button

`Precondition:` A Provider has a bid on the task requested

`Postcondition:` Kick the Provider out of bidding and delete bid

`Basic flow:`
1. Task provider clicks decline bid button
2. System deletes bid 

`Exceptions:`
* If there are no other bidders then the task status changes back to requested

***
### Review management
## 22. Write Review for target user 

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

## 23. View reviews of target user 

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

## 24. View my reviews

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
### Misc.
## 25. View geolocation details of a task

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
* 1 If there is no location details about a task then no minimap is displayed
* 3 If user has location services on then also have an indicator of the user's location

***

##  26. View map of tasks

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

##  28. Compress incoming photos

`Participators:` Requester 

`Goal:` Incoming photos greater than 65536 bytes are compressed to 65536 bytes

`Trigger:` Requester uploads photo with file size greater than 65536 bytes 

`Precondition:` Number of existing photos not greater than 9

`Postcondition:` Uploaded photo compressed to 65536 bytes and added to database 

`Basic flow:`
1. 
2. 
3. 

`Exceptions:`
* 
* 

***

### drafts
## . View photograph

`Participators:` Requester or Provider

`Goal:` Requester or Provider can view full sized photographs

`Trigger:` Requester or Provider taps on a thumbnail for a photograph

`Precondition:` Requester or Provider are viewing all details for a given task, There is at least one photograph attached to the task

`Postcondition:` The full sized photograph is displayed

`Basic flow:`
1. Requester or Provider taps on a thumbnail for a photograph
2. The full sized photograph is displayed

`Exceptions:`
* ...


***

## . Add geolocation
 
`Participators:` Requester

`Goal:` Requester adds a location to the details of the task

`Trigger:` Requester chooses to add a location detail when editing/creating their task

`Precondition:` Requester has added a task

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


## . View bids on task

`Participators:` User

`Goal:` List all the bids on a task

`Trigger:` User selects to view a task

`Precondition:` Task exists

`Postcondition:` System lists the bids on a task 

`Basic flow:`
1. User clicks to view a task
2. System lists the bids on a task

`Exceptions:`
* 2 If no bids on the task
* 2.1 System displays 'no bids' message of some sort

***

## . Map of tasks

`Participators:` User

`Goal:` User sees map of nearby tasks

`Trigger:` User presses on a map/nearby tasks button

`Precondition:` None

`Postcondition:` User is greeted with a 5km map of their area and nearby tasks

`Basic flow:`
1. Task provider clicks Map/Nearby tasks button
2. System obtains displays an interactive map with all nearby tasks

`Exceptions:`
none

***






##  temp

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
