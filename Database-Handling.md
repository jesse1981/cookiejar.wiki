Going from the information described in [[configuration]], you can specify your primary database connection in the [Database] group.  The key **DB_TYPE** allows for the following:

* mysql
* psql
* isql
* mssql

Once you have these specified, you can make a connection to this default database simply like so:

    $db = new database();
    ...

And you can make your queries through to this object.  The keys for this group are reserved to not be used as global constants, but you can actually use the same keys in other groups, in order to make connections to multiple databases.  To do this, simply make a new group in the settings with a name of your choice, and then use the Cookie Jar Helper function to create a connection using those parameters.  For instance, in the settings you can have:

    [MyOtherConnection]
    DB_TYPE=mssql
    DB_SERVER=192.168.1.7
    DB_PORT=""
    DB_NAME=adventureworks
    DB_USER=user
    DB_PASS=pass

And then in the controller, you can have:

    $db = getOtherConnection("MyOtherConnection")
    ...

And it will return the same object with a connection to that particular database.