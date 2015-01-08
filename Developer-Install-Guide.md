##This is the developer install guide##

Before you start you will need more files than are included in this repository.

files: 
fc3.dump (please keep this file in your ~/downloads folder)
weather files:
   cbac.txt
   cbtv.txt
   noaa-COZ012.txt

Also please follow this guide to setup a sshkey and copy it into your github account: [sshkey creation](http://superuser.com/questions/760907/forgot-password-to-id-rsa)

###please follow the following steps exactly to install the Flying Cracker Repo on your machine###

#####First to setup up postgres database:#####

1.  download [Postgres](http://postgresapp.com/)
2.  run the dmg (it should cause an elephant to appear in the top navbar)
3.  click on the elephant, open psql
4.  # create database flyingcracker;

#####now in the terminal:#####

1.  $ export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin  (# note: Path= refers to path where postgres.app was installed)
2.  $ pg_restore -d flyingcracker -O -h localhost ~/Downloads/fc3.dump

#####Navigate within terminal to the directory in which you would like to install the environment#####

1.  $ pip install virtualenv
2.  $ virtualenv flyingcracker
3.  $ cd flyingcracker
4.  $ mkdir media
5.  $ cd media
6.  $ mkdir weather  (move the weather files into weather via $ cp or in finder)
7.  $ cd ../
8.  $ source bin/activate
9.  $ pip install -e git+ssh://git@github.com/grahamu/flyingcracker.git#egg=fc3
10.  $ cd src/fc3
11.  $ export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin 
12.  $ pip install -U -r requirements.pip

Now in your favorite text editor you'll need to go into fc3/settings/dev.py and enter your user name for your database and a password if you specified one

#####In order to run the server you will have to specify a settings file to use, fc3/settings/dev.py is designed to be run on a local development server#####

$ python manage.py runserver --settings=fc3.settings.dev
