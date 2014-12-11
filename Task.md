####About the Task Module
***
Stores Task information (i.e. a title, description, assignee, due date, etc.), and also handles Task creation.  For Crack-n, Tasks are the fundamental unit of work distribution– they're what is actually assigned to an individual User.  Tasks constitute a Phase, and there are usually multiple tasks associated with a single Phase.

####Route Documentation
***

#####get /projects/:project_id/phases/:phase_id/tasks

Returns all Tasks associated with the project_id and phase_id parameters.

######_In Use:_

`http://localhost:3000/projects/548923a4f018a94b26f54cae/phases/5qwsjq3a4f01fqwx08f54cjw/tasks`

######_Request:_ 

`null`

######_Response:_ 

`Array of Task json objects`

***

#####post /projects/:project_id/phases/:phase_id/tasks

Add a new task that will be associated with the project_id and phase_id parameters using an application/json request that contains the variables _name_, _description_, _assignedMembers_, and _dueDates_.  Note that _dueDates_ and _assignedMembers_ are optional.

######_Request:_ 

`{
"name" : "Procedural write up",
"description" : "lab documentation, procedure report"
}`


######_Response:_ 

`HTTP status code 201: <created Task json object>`

***

#####get /projects/:project_id/phases/:phase_id/tasks/:task_id

Returns a single Task associated with the project_id, phase_id, and task_id parameters.

######_In Use:_

`http://localhost:3000/projects/548923a4f018a94b26f54cae/phases/5qwsjq3a4f01fqwx08f54cjw/tasks/248sq23a4os10wnq94b62xqa`

######_Request:_ 

`null`

######_Response:_ 

`{
"name" : "Schedule meeting",
"completed": false,
"description": "Call T.A. and get a meeting",
"DueDates": "2014-12-11T04:57:07.342Z"
}`

***

#####put /projects/:project_id/phases/:phase_id/tasks/:task_id

Edits the Task associated with the project_id, phase_id, and task_id parameters using an application/json request.  Possible members include _name_, _completed_, _description_, _assignedMembers_, or _dueDates_.  Note that none of these members are required and the function may update one or multiple variables.


######_Request:_ 

`{
"name" : "Project lab 3",
"completed: "True"
}`

######_Response:_ 

`HTTP status code 200: Successfully edited task!`

***

#####delete /projects/:project_id/phases/:phase_id/tasks/:task_id

Delete the Task associated with the project_id, phase_id, and task_id parameters.

######_Request:_ 

`null`

######_Response:_ 

`HTTP status code 200: Successfully deleted task!`

***

#####put /projects/:project_id/phases/:phase_id/tasks/:task_id/complete

Set the _completed_ member true of the task associated with the project_id, phase_id, and task_id parameters.


######_Request:_ 

`null`

######_Response:_ 

`HTTP status code 200: <modified Task json object>`

***
