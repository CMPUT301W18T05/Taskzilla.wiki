[View fullsize](https://github.com/CMPUT301W18T05/Taskzilla/blob/master/doc/mockup.png?raw=true)
![taskzilla storyboard](https://github.com/CMPUT301W18T05/Taskzilla/blob/master/doc/mockup.png?raw=true)

<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/search.png?raw=true" width=150></img>
<br />
This screen allows the user to search for a task by name or click the map icon in the top right corner to view nearby tasks.
<br />
<hr />
<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/add_tasks.png?raw=true" width=150></img>
<br />
This screen allows the user to request a task by inputting a title, description and location. The user also has the option to add photos to the task.
<br />
<hr />
<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/mytasks_requester.png?raw=true" width=150></img>
<br />
This screen allows the user to view a list of tasks that they are assigned to. Showing the title, status, username and accepted bid of the request. The user can also click on
the task for more details and has the option to sort the list.
<br />
<hr />
<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/mytasks.png?raw=true" width=150></img>
<br />
This screen allows the user to view a list of tasks that they have requested. A new task can be added by tapping the plus button. The user can also click on the task for more details and has the option to sort the list.
<br />
<hr />
<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/view_task.png?raw=true" width=150></img>
<br />
This screen allows the user to view details of a task such as the task name, location, requester and photos. This screen will show whenever a task in a list is tapped on. The status will either be Assigned, Bidded, Requested or Done depending on the status of the task. Tapping on a thumbnail will show an enlarged view of the photo. Tapping on a username will show a page with the user details. Tapping on the map thumbnail will open a map with a more detailed view.
<br />
<hr />
<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/login.png?raw=true" width=150></img>
<br />
This screen is the first to show when the user opens the application. This allows the user to login if they are already signed up or start the sign up process if they wish to sign up.
<br />
<hr />
<img src="https://github.com/CMPUT301W18T05/Taskzilla/blob/master/screens/view_profile.png?raw=true" width=150></img>
<br />
This screen allows the user to view their own profile or the profile of another user. This screen will show whenever a user taps a username on a page.
<br />

***
The numbers on the following flows refer to a stage in the above storyboard.

# Task management
## 1. List all tasks

`Flow:` 1 --> 2 --> 7

***

## 2. Search for task

`Flow:` 1 --> 2 --> 7 --> 8 

***

## 3. Add task

`Flow:` 1 --> 4 --> 10 --> tap Add Task

***

## 4. Delete task

`Flow:` 1 --> 2 --> 4 --> 12 -> tap trash

***

## 5. Edit tasks

`Flow:` 1 --> 2 --> 4 --> 12 --> tap edit


***

## 6. Change status of task

`Flow:` 1 --> 2 --> 4 --> 12

***

## 7. View my assigned tasks

`Flow:` 1 --> 2 --> 4 --> tap provider

***

## 8. View my requested tasks

`Flow:` 1 --> 2 --> 4 

***

## 9. View selected task info

`Flow:` 1 --> 2 --> 4 --> 12

***

## 10. View bids on task

`Flow:` 1 --> 2 --> 4 --> 12 

***

# User profile management
## 11. View other profiles

`Flow:` Anywhere there is a username --> 15.

***

## 12. Edit profile

`Flow:` 1 --> 2 --> 9 --> 3

***

## 13. Create new profile

`Flow:` 1 --> 3

***

## 14. User login
`Flow:` 1

***

##  15. View my profile

`Flow:` 1 --> 2 --> 9

***

# Bid management
## 16. Bid/rebid on task

`Flow:` 1 --> 2 --> 7 --> 8 --> 6 --> 14

***

## 17. Accept bid on my task

`Flow:` 1 --> 2 --> 4 --> 12 --> 13

***

## 19. Decline bid on my task

`Flow:` 1 --> 2 --> 4 --> 12 --> 13

***

# Photographs
## 20. Attach photograph

`Flow:` 1 --> 2 --> 4 --> 10 --> tap add photo

***

## 21. Compress incoming photos

`Flow:` 

***

## 22. View photograph

`Flow:` 6 (tap on photo) --> 18

***

# Geolocation and Maps
##  23. View map of tasks

`Flow:` 1 --> 2 --> 7 tap map icon --> 8 (Search shows nearby tasks) --> 17

***

## 24. View geolocation details of a task

`Flow:` 1 --> 2 --> 7 --> 8 --> 6 (tap on map) --> 19

***

## 25. Add geolocation
 
`Flow:` 

***

# Offline Management
##  26. Offline task management

`Flow:` 

***

# Notifications
## 27. User notified when someone bids on their task

'Flow:'

***

## 28. User notified when bid is accepted/declined

'Flow:'

***

## 29. User notified when task bidded on is deleted

'Flow:'

***

# Wow Factors
## 30. Write Review for target user 

`Flow:` 

***

## 31. View reviews of target user 

`Flow:` 

***

## 32. View my reviews

`Flow:` 

***

## 33. Color wheel

'Flow:'

***
