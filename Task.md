####About the Task Module
***
Stores Task information (i.e. a title, description, assignee, due date, etc.), and also handles Task creation.  For Crack-n, Tasks are the fundamental unit of work distribution– they're what is actually assigned to an individual User.  Tasks constitute a Phase, and there are usually multiple tasks associated with a single Phase.

####Route Documentation
***

#####get /projects/:project_id/phases/:phase_id/tasks

Returns all tasks associated with the project_id and phase_id parameters.

######_In Use:_

``

######_Request:_ 

``

######_Response:_ 

``

***

#####post /projects/:project_id/phases/:phase_id/tasks


######_In Use:_

``

######_Request:_ 

``

######_Response:_ 

``

***

#####get /projects/:project_id/phases/:phase_id/tasks/:task_id


######_In Use:_

``

######_Request:_ 

``

######_Response:_ 

``

***

#####put /projects/:project_id/phases/:phase_id/tasks/:task_id


######_In Use:_

``

######_Request:_ 

``

######_Response:_ 

``

***

#####delete /projects/:project_id/phases/:phase_id/tasks/:task_id


######_In Use:_

``

######_Request:_ 

``

######_Response:_ 

``

***

#####put /projects/:project_id/phases/:phase_id/tasks/:task_id/complete


######_In Use:_

``

######_Request:_ 

``

######_Response:_ 

``

***
