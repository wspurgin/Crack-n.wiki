####About the Phase Module
***

A sub-module of Project that stores Phase information (i.e. start and end dates, percentage completed, and Tasks), and also handles Phase creation.  Projects are comprised of Phases, Phases are comprised of Tasks, and there can be multiple Tasks associated with any given Phase.


####Route Documentation
***

#####get '/projects/:project_id/phases'

Returns all Phases associated with a Project.

######_In Use:_

`http://localhost:3000/projects/548923a4f018a94b26f54cae/phases`

######_Request:_ 

`null`

######_Response:_ 

`Array of json Phase objects`

***

#####post '/projects/:project_id/phases'

Adds a new Phase to the specified Project using a application/json request with the members _name_, _startDate_, and _endDate_.

######_Request:_ 

`{ "name" : "Lab Project 1",
"startDate" : "2014-12-11T05:01:20.280Z",
"endDate" : "2014-12-24T05:05:00.280Z" }`

######_Response:_ 

`HTTP status code 201: <Added Phase json object>`

***

#####get '/projects/:project_id/phases/:phase_id'

Returns a json of the Phase associated with the phase_id and project_id parameters.

######_In Use:_

`/projects/548923a4f018a94b26f54cae/phases/54892423f018a94b26f54caf`

######_Request:_ 

`null`

######_Response:_ 

`{"username":"PacoPicaso","user_id":"54892339f018a94b26f54cad","body":"complete the lab 3 write up","_id":"54892423f018a94b26f54caf","timeSent":"2014-12-11T04:57:07.342Z"}`

***

#####put '/projects/:project_id/phases/:phase_id'

Edit the members of the Phase associated with the phase_id and project_id parameters.

######_In Use:_

`/projects/548923a4f018a94b26f54cae/phases/54892423f018a94b26f54caf`

######_Request:_ 

`{"username":"PacoPicaso","user_id":"54892339f018a94b26f54cad","body":"proof read the lab 4 writeup","_id":"54892423f018a94b26f54caf","timeSent":"2014-12-11T04:57:07.342Z"}`


######_Response:_ 

`HTTP status code 200: Successfully edited phase`

***

#####delete '/projects/:project_id/phases/:phase_id'

Delete the Phase associated with the phase_id and project_id parameters.

######_In Use:_

`/projects/548923a4f018a94b26f54cae/phases/54892423f018a94b26f54caf`

######_Request:_ 

`null`

######_Response:_ 

`HTTP status code 200: Successfully removed phase`

***