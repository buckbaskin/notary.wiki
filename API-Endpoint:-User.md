
### ```/u.json``` POST

Based on the content of the JSON posted, this can perform a variety of operations, including:
- Create: ex. ```{'action': 'create', 'username': ..., 'password': ...}```. Creates a new user if the username is unique, and it will return the new user id, or an empty response if the username is taken.
- Read: ex. ```{'action': 'read', 'atoken': ..., 'username': 'username'}```. If the auth token matches the username, the server will return the user object to the client in JSON form. 
- Login: ex. ```{'action': 'login', 'username': ..., 'password': ...}```. Creates a new login token, and returns it. This will be useful for 5 minutes, and will be renewed each time a request is sent to the server up to a point where it has been logged in too long and require a new login.
- Update: ex. ```{'action': 'update', 'atoken': ..., 'user': { note object } }```. If the auth token matches the user object, the server will update the user object and return the new version to the client in JSON form.
- Delete: ex. ```{'action': 'delete', 'atoken': ..., 'username': ... }```. If the auth token matches the user, the user will be removed from the system.