####About the Message Board Module
***
Sub-module of Project that handles message posting and storage.  There is 1 associated with every Project, and on the front-end it's rendered on the Project page.

####Route Documentation
***

#####get '/projects/:project_id/messages'

Returns all messages associated with the project_id parameter.

######_In Use:_

`/projects/548923a4f018a94b26f54cae/messages`

######_Request:_ 

`null`

######_Response:_ 

`Array of json message objects`

***

#####post '/projects/:project_id/messages'

Adds a new message to the project associated with the project_id parameter.

######_Request:_ 

`{ "user_id" : "54892339f018a94b26f54cad",
"username" : "PacoPicaso",
"body" : "Hey guys, whatsup" }`

######_Response:_ 

`HTTP status code 200: <message json>`

***