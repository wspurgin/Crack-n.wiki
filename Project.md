####About the Project Module
***
Holds all project information (i.e. team-members, owner id, etc.), and also handles adding and removing team-members.  Note that calling any project route requires the user to be logged in.

####Route Documentation
***

#####get '/projects' 

Returns a json object array of all projects associated with the logged in user.

######_Request:_ 

`null`

######_Response:_ 

`Array of Project json objects`

***

#####post '/projects'

Creates a new Project using Project _name_, _startDate_, _endDate_, _owner_, and _members_, passed in an application/json request body.  Note that specifying start and end is optional.  For format of the members array entries, refer to the '/projects/:project_id/members' route.

######_Request:_ 

`{
"name" : "Chem Lab Group 2",
"startDate" : "2014-12-11T04:55:00.723Z",
"endDate" : "2014-12-24T05:00:00.723Z",
"owner" : "John Doe",
"members" : []
}
`

######_Response:_ 

`HTTP status code 201`

***

#####get '/projects/:project_id'

Returns the single json Project associated with the project_id parameter. 

######_In Use:_

`http://localhost:3000/projects/548923a4f018a94b26f54cae`

######_Request:_ 

`null`

######_Response:_ 

`Project json object`

***

#####delete '/projects/:project_id'

Deletes the Project associated with the project_id parameter from the Project mongoose database.

######_In Use:_

`http://localhost:3000/projects/548923a4f018a94b26f54cae`

######_Request:_ 

`null`

######_Response:_ 

`HTTP status code 200 : Project Deleted`

***

#####post '/projects/:project_id/members'

Adds a member to the project's members array using a member object passed in an application/json request that contains an __id_, _permission_, and _name_.  Note that the only valid permission levels are "admin", "general", and "read_only".

######_Request:_ 

`{
"_id" : "5d8923x4f080xqw9u26qu22a",
"name" : "Patrick Webber",
"permission" : "general"
}
`

######_Response:_ 

`HTTP status code 201: User added successfully`

***

#####put '/projects/:project_id/members'

Changes a user's permission level using a permission string passed in an application/json request.

######_In Use:_

`http://localhost:3000/projects/548923a4f018a94b26f54cae/members`

######_Request:_ 

`{
"member_id" : "5d8923x4f080xqw9u26qu22a",
"permission" : "read_only"
}
`

######_Response:_ 

`HTTP status code 201: Member edited successfully`

***

#####delete '/projects/:project_id/members/member_id'

Removes a member from the project's member list.  

######_TODO_: 

Verify that this route works, because I remember Anna saying it doesn't.  Upon looking at the function thoroughly, it seems that 1) the removeMember function in custom/server/controller/project.js expects the member_id to be passed as a parameter, but the route doesn't include a ":member_id".  Notice how the project_id parameter is included in the route:  "/:project_id"; this is how member_id would have to be to be if it's a parameter, but its not. And 2) the admin authentication doesn't work as intended. The .exec only takes place _after_ the .update has occurred on the Project Database– for it to work correctly the authentication has to happen before the update query.

***