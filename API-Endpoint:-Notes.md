### ```/n.json``` POST

Based on the content of the JSON posted, this can perform a variety of operations, including:
- Create: ex. ```{'atoken': [username, token] , 'action': 'create', 'notes': [list of partial note objects] }```. If the atoken pair matches, create a note for each note object based on the information passed in for the user. If there is missing information in the given object, the default value will be filled in instead.

- Read: ```{'action': 'read', ... } guesses read type based on data. Order of precedence
  - Read One: ex. ```{'action': 'readone', '_id': '57a...'}```
  - Read Many: ex. ```{'action': 'readmany', 'sort_by': 'date', 'page':0, 'count': 100 }```
    - ```sort_by```: 'title', 'meta', 'content', 'created', 'updated'. default is 'title'
    - ```page```: if there are more than the specified count, chose which page to render. If it is invalid, choose 0.
    - ```count```: number of notes to return. Max 100. Note, count is not yet implemented.
- Update: ```{'action': 'update', 'notes': [ list of note objects to save/update ] }```. Returns {'response': 'success'}
- Delete: ```{'action': 'delete', 'ids' : [ list of note ids to delete ] }```. Returns {'response': 'success'}