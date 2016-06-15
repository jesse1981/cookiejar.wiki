Cookie Jar's primary configuration is done so in the **settings.ini** located in the root directory.  Effectively, when a page/API is loaded, every key in this file becomes a global constant, except for the following keys:

* DB_TYPE
* DB_SERVER
* DB_PORT
* DB_NAME
* DB_USER
* DB_PASS

This is simply reserved for its own database handling.  The system does allow for multiple simultaneous connections however, and we get in to that in to the [[Database Handling]] chapter.