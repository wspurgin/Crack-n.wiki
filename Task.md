####About the Task Module
***
Stores Task information (i.e. a title, description, assignee, due date, etc.), and also handles Task creation.  For Crack-n, Tasks are the fundamental unit of work distribution– they're what is actually assigned to an individual User.  Tasks constitute a Phase, and there are usually multiple tasks associated with a single Phase.

####Route Documentation
***

#####get /projects/:project_id/phases/:phase_id/tasks

#####post /projects/:project_id/phases/:phase_id/tasks

#####get /projects/:project_id/phases/:phase_id/tasks/:task_id

#####put /projects/:project_id/phases/:phase_id/tasks/:task_id

#####delete /projects/:project_id/phases/:phase_id/tasks/:task_id

#####put /projects/:project_id/phases/:phase_id/tasks/:task_id/complete
