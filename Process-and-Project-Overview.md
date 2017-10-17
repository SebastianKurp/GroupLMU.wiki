**OVERVIEW**

The focus of this project was to expand upon our previous three projects in which we created command line interfaces which allowed a user to search the contents of text files in a given directory. We sought to implement five new features:
* A web based GUI for the user to interact with
* Store the notes in the cloud
* Gamify the process of taking notes
* Allow for OAuth login
* Highlight note contents

**CHALLENGES**

There were several challenges we came across in building this project. The largest ones were the question of how to store content ‘highlighted’ by Javascript to the SQL database being mapped to by a Python framework, understanding how the Django framework worked (URL redirects, views, etc), how to host a website with cloud storage, styling for different computers, and how to implement OAuth. These challenges are discussed in more detail in the project feature documentation.

**TEAMWORK**

Assign Roles

Roles within the project were assigned almost immediately with Eva manning documentation, Paul and Sebastian tackling the front end, and Abdul and Cat managing the website backend. There were of course several occasions where team members jumped in to assist where needed with styling, Django forms, etc. Roles served as a focus point, not a limitation.


Branching, merging and….conflicts

The project resulted in a total of 8 branches. This is because Cats should not be allowed to climb trees as they will inevitably jump from branch to branch, mess with your code, and then put in pull requests to be let back in.
There were numerous merge conflicts experienced, the most problematic having to do with the db.sqlite3 file. If significant changes had been made to the database on one branch but not another the resulting merge could result in an unusable database when traditional merge tools (kdiff3, vimdiff) were used to try to resolve them. 

Communication

Methods of communication:
* ZenHub
* Basecamp
* In person meetings
* Google Hangouts
* Zoom

Cons with communication:

Basecamp is an excellent method of communication given that you remember to directly ‘@’ anyone who you may need to read your message in a timely manner. Often group members would log on and see extensive chat history without ever having received notification as no one had directly spoken to them.

Pros with communication:

ZenHub allowed for task assignment which helped clarify roles, but in person meetings were the most helpful as you can often communicate far easier and faster when everyone is looking at the same screen and talking rather than typing.

**Afterthoughts**

Some things that we could have done differently to save time and energy:
*Clarify structure of data being stored
*Ensure everyone had a clear understanding of the framework being used before assigning tasks within the projects
