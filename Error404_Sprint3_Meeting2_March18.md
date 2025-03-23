# SPRINT 3 MEETING 2
* Type: Regular
* Date: Monday, March 18, 2025
* Scheduled meeting time: 9:30 pm
* Format & Location: Online on Discord

## Attendees
| Present| Absent |
| ------------------- | ---------- | 
| Adam Purcell (Scrum master)        | | 
| Amanda Yuen  (Development)       | | 
| Annie Nguyen Ly (Secretary)     | | 
| Asley Kate Antonio (Development)  | | 
| Tonny Zhao (Product Owner)          | | 
| Ysa Francesca Sison (Development) | Planned absence, team was notified in advance | 

## Call to Order
The regular meeting on March 18, 2025, was called to order at 9:30 pm.

## Agenda Items

### 1. Sprint 3 tasks that are due for March 21 (Last seen timestamp, Online offline, Quoting)
* The emoji support task is already covered. Adam ran the  
* Discussed about the quoting tasks. The interpretation is that the user can "reply" to other user's messages. For the backend, there might be a new property needed to be add to either the user or message object. For the frontend side, Tonny asked if the team wanted to display notifications. The replies should be rendered at the start from the database, more of a CSS thing. 
* Leave channel was tested 
* Requests and invites were tested 
* Amanda discussed that the team could use web sockets for the timestamp task, Adam suggested long pulling. 


### 2. Fixes and Updates 
* Tonny did a revamping of the frontend 
* Adam fixed the refreshing problems. When the user refresh, they usually get "kicked out" and need to sign up again, now it just refreshes the page while keeping the user signed in. 


### 3. Bugs 
* Direct messages are created in duplicates 
* There shouldn't be any direct message with the user only 
* Users shouldn't be able to leave general, frontend team will need to take care of it, in the future. 
* The invite works but when the user accepts it, the invite gets duplicated in the inbox 



### 4. Tasks division
* Team discussed about how to implement the timestamps/last seen and online, offline
* Adam suggested that within the logout routine, the offline property and indicator would be implemented. 
* A watch for the key strokes should be implemented for the away indicators. The frontend will have to learn about to complete the task. 
## Frontend:
* Dashboard: Add a small dot that can be grayed out if the user if offline and green if it's online. 
It was decided that the dashboard would be displayed on the sidebar of each team. The user will have a dot added beside it.  

## Backend: 
* Online and offline should be implemented within the login and logout functions
* The backend team discussed that we could implement a status property to the user, sendStatus API endpoint that can be used within the frontend to update the status. 
* Annie suggested that the frontend team should implement a "dot" to add to the connected user.
* Within the log out, the last seen timestamp, a property to the user, should be updated. 
* A "heartbeat" should be implemented to detected if the user is still connected or not. Helps preventing the issue where the user doesn't properly logs out. -- ping endpoint and getLastSeen endpoint
* Quoting: adding a quote property to the messages with a reply function or updating the sendMessage function that we currently have 

Quoting task - Adam 
Status - Asley 
Ping - Annie 


### 5. Team deadline for sprint 3 and fourth feature implementation
* The team discussed that, as we all have deadlines, quizzes and labs due soon, ideally the tasks for sprint 3 would be done for Friday but realistically the deadline would be for Sunday. 
* Annie suggested that the team should discuss the 4th feature and leave the identified bugs to be completed within Sprint 4. 
* The team eliminated the options of file sharing as our database, MongoDB, only has 5 GB of capacity. 
* The team has decided to implement chatbot. It might be implemented using Gemini.  


## Votes
None.

## Reports
None.

## Open Forum or General Discussion
None.

## Next Meeting
TBD

## Adjournment
This meeting was adjourned at 10:35 pm for the frontend team.
This meeting was adjourned at 10:47 pm for the backend team. 

## Signature
Annie Nguyen Ly (backend) <br />
Finalized on March 18, 2025.

**Scrum master:** Adam Purcell <br />
**Secretary:** Annie Nguyen Ly 
