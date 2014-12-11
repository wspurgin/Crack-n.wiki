####About the User Module
***

Stores account information (i.e. account name, email, etc.), and also handles user validations, lookup, login, and deletion.

####Route Documentation
***

#####get /logout
Calls NodeJS Passport function logout(), which terminates user login session. Redirects user to root path, the logged-out homescreen.  Takes an empty get request. Example Usage:

`<a href="/logout" Log out>`

#####get /users/me
Returns a json object containing the current user's information.  Takes an empty get request.

Returns HTTP status code `200`


#####put /users/me
Changes the attributes of the current user.  Takes an application/json put request that contains the updated _name_, _email_, and _username_ members.

######Request: 
`{
"name" : "John Doe",
"email" : "johnyd@gmail.net",
"username" : "JohnD23"
}`

######Response: 
HTTP status code `200`


#####post /change
Changed an existing user's password.  Takes an application/json put request that contains the user's _email_, _password_, a _newPassword_, and another _confirmNewPassword_:

`{
"email" : "johnyd@gmail.net",
"password" : "secretpassword",
"newPassword" : "newsecret",
"confirmNewPassword" : "newsecret"
}`

Returns HTTP status code `200`


#####get /users/
Search for a user using a regex of a username or email.  Takes a query containing the substring.  Example usage:

`http://localhost:3000/users?q=pab`

#####get /auth/.../

#####post /users/me/delete
