##This is the developer install guide##

Before you start you will need more files than are included in this repository.

files: 
fc3.dump (please keep this file in your ~/downloads folder)
weather files:
   cbac.txt
   cbtv.txt
   noaa-COZ012.txt

###please follow the following steps exactly to install the Flying Cracker Repo on your machine###

#####First to setup up postgres database:#####

1.  download [Postgres](http://postgresapp.com/)
2.  run the dng (it should cause an elephant to appear in the top navbar)
3.  click on the elephant, open psql
4.  # create database flyingcracker;

#####now in the terminal:#####

5.  $ export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin  (# note: Path= refers to path where postgres.app was installed)
6.  $ pg_restore -d flyingcracker -O -h localhost ~/Downloads/fc3.dump

#####Navigate within terminal to the directory in which you would like to install the environment#####

7.  $ pip install virtualenv
8.  $ virtualenv flyingcracker
9.  $ cd flyingcracker

10. $ mkdir media
11. $ cd media
12.  $ mkdir weather  (move the weather files into weather via $ cp or in finder)
13.  $ cd ../

14.  $ source bin/activate
15.  $ pip install -e git+ssh://git@github.com/grahamu/flyingcracker.git#egg=fc3
16.  $ cd src/fc3
17.  $ export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin 
18.  $ pip install -U -r requirements.pip


#####In order to run the server you will have to specify a settings file to use, fc3/settings/dev.py is designed to be run on a local development server#####

$ python manage.py runserver --settings=fc3.settings.dev
