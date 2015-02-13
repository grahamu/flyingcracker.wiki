The staging is installed on a server hosted by webfaction

To enable auto-login to the server (this is very simple) you can follow these steps:

--if you don't have an ssh public/private key pair you can create a new one--

* $ ssh-keygen -t rsa -C "your_email@example.com" [enter]   
enter directory, just press:[enter]   
type a password if you'd like [enter]   
same password[enter]  
* $ vim ~/.ssh/id_rsa.pub then copy the entire key

--Next you'll login to the server--

* $ ssh <username>@<host name>.webfactional.com   
--or--   
* $ ssh **host_name**.webfactional.com #enter your password   
* $ vim ~/.ssh/authorized_keys and paste the public key into that file.
* $ chmod 600 ~/.ssh/authorized_keys    
Now try logging off with $ exit and then $ ssh _remote_host_ and it should auto login


--These next steps will be executed from within the server--

* $ easy_install-2.7 pip #this installs the version of pip that uses python 2.7, required for django use.
* $ pip install virtualenv

--installing setting up the environment--  

* cd into the webapp, e.g. $ cd /home/graham/webapps/fc3staging
* rm -R myproject   # we won't need that  
* $ virtualenv .  
* 
