####About the User Module
***

Stores account information (i.e. account name, email, etc.), and also handles user validations, lookup, login, and deletion.

####Route Documentation
***

#####get /logout
Calls NodeJS Passport function logout(), which terminates user login session. Redirects user to root path, the logged-out homescreen.  Takes an empty get request.

`<a href="/logout" Log out>`

#####get /users/me
Returns a json object containing the current user's information.  Takes an empty get request.


#####put /users/me
Changes the attributes of the current user.  Takes an application/json put request contains the updated name, email, and username:

`{
"name" : "Pablo Picasso",
"email" : "nigelgilbert@sbcglobal.net",
"username" : "PabloPicaso"
}`

Response:

200



#####post /reset/:token

#####post /change

#####get /users/

#####get /auth/.../

#####post /users/me/delete
