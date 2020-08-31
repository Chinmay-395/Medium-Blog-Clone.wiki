The Django-Web-App is named as mediumBlog wherein I have created 3 sub-apps 
### 1. accounts
  This accounts app has the JWT authentication which leverages the external-API of the Django-Rest-Framework
### 2. posts
  The posts model has several fields which are 
      1. user    ==> a foreign-key field to the user
      2. title   ==> For the title of the project
      3. content ==> this will have the Rich-Text-Editor so that the posts can have different fonts and other fancy stuff
  The posts model has its own PostManager.
### 3. comments