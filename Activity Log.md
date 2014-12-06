####About the Activity Log Module
***
A sub-module of Project that stores the member Activity (i.e. if a member is added or deleted, if a message is posted, etc.), and also handles creating log entries.  Note that this feature is not fully supported (in that it's simply not rendered on the Project Page).  However, the logging is implemented and Crack-n has a functional Activity Log that stores all User activity associated with any given Project.

####Route Documentation
***

#####get /projects/:project_id/activity