postgres is very finicky about privileges and users  


[Good Guide for Basics](http://www.postgresql.org/docs/9.2/static/app-pgrestore.html)  

Generally I've had the best luck with creating a user on bash:  

$ useradd LOGIN-NAME  
then you can switch into a new user with the following command:  
$ sudo -u user2 zsh  

Best is to create the user: postgres and let that super user handle all your postgres needs.  

to drop a database: $ dropdb **_database_name_**  
to create a database: $ createdb **_database_name_**  
to restore a database from .dump file: $ pg_restore -O -d **_database_name_** **_file_name_**  