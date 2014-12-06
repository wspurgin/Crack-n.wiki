####About the Phase Module
***

A sub-module of Project that stores Phase information (i.e. start and end dates, percentage completed, and Tasks), and also handles Phase creation.  Projects are comprised of Phases, Phases are comprised of Tasks, and there can be multiple Tasks associated with any given Phase.


####Route Documentation
***

#####get /projects/:project_id/phases

#####post /projects/:project_id/phases

#####get /projects/:project_id/phases/:phase_id

#####put /projects/:project_id/phases/:phase_id

#####delete /projects/:project_id/phases/:phase_id