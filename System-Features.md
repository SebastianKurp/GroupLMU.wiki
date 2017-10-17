Feature One

Web Based Gui -- Django

`Django is a web framework based heavily around the MVC pattern. The ‘model’ is literally named models.py -- this allows you the access the data of the website. The templates function as views, these are what the user sees on their monitor and interact with. The ‘views’ are actually the controller for Django, they coordinate what the user does to the actual view (template) with the data in the database.`
`This framework was new to everyone in the project and chosen because at a glance it appeared straightforward to work with and is Python based; Abdul, Sebastian, and Cat had all coded their previous projects in Python.`
`While many aspects of Django made creating the site easier (storage and user auth was largely simplified) as the project went on the complexity of working with it became obvious as new templates, views, and especially forms were added.`

Feature Two

Cloud Storage

`There were several attempts at hosting this website with it ultimately being successful using Elastic Beanstalk on AWS. Heroku was attempted multiple times but never successfully launched. Although the application was built using a Django framework Heroku continually rejected the Python buildpack for the project. Frustrating this further the documentation for deploying on Heroku specified to use gunicorn which will not run on Windows machines. It was attempted on a Linux virtual machine, but this also failed.`

Feature Three

Gamification

`Gamification is the application of a reward system to, in this case, a software application.  Typically when an app is gamified the user will receive rewards/badges for specific achievements.  For example, with FitBit the user receives awards for reaching specific fitness goals, and on DuoLingo the user is able to unlock new lessons the more fluent they become in whatever language they’re learning.`
`By clicking the trophy button in the top right corner the user is able to see what awards they have achieved.  There are four badges to obtain: bronze, silver, gold, and diamond with respective achievements of saving 10, 25, 50, and 100 notes.  This will hopefully motivate the user to save more notes on the system.  This feature is slowly becoming more commonplace in apps so it is only natural that we would include it here to add familiarity and a small sense of competition to the app.`


Feature Four

Login / OAuth

`OAuth stands for ‘Open Authentication’ and provides a secure sign in using a third party website such as Google, Facebook, or GitHub.  While there are admittedly some problems with OAuth, within the scope of this project we did not deem them serious enough to avoid attempting OAuth all together.`
`The OAuth goal was a bit ambitious with the hopes of including login to Google and from there storage in Google Drive. Due to time constraints only OAuth with Github was successfully deployed with no storage component. This was achieved with the help of a Python library, Python Social Auth. Documentation for that library may be found here: http://python-social-auth.readthedocs.io/en/latest/`


Feature Five

Note highlighting

`Originally this was seen as an easy feature to tack on to flesh out the project, but it ended up being one of the team’s longest lasting challenges.  In its current state the user is able to highlight any part of the contents of their notes.  These highlighted words/phrases are not currently stored anywhere.`

Testing

`Because the project was originally Python based, we looked into PyUnit for unit testing.`
