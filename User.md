####About the User Module
***

Stores account information (i.e. account name, email, etc.), and also handles user validations, lookup, login, and deletion.

####Route Documentation
***

#####get /logout
Calls NodeJS Passport function logout(), which terminates user login session. Redirects user to root path, the logged-out homescreen.  Takes only an empty request.

`<a href="/logout" Log out>`

#####get /users/me
Returns an html document with containing user Crack-n content information used to render 

Usage:


#####put /users/me

#####post /reset/:token

#####post /change

#####get /users/

#####get /auth/.../

#####post /users/me/delete
