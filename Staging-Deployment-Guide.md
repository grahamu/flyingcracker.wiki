Staging branch code is deployed to Webfaction and served by ullrichsoftware.com.

# Deployment

Requires SSH access to the Webfaction server. See instructions at the bottom of this page.

From the flyingcracker-project directory invoke these commands:

    cd ansible
    ansible-playbook -i hosts staging.yml

This command invokes ansible-playbook using our "hosts" and "staging.yml" files.
Use the `-vvv` option for verbose output.


## Adding an SSH key to Webfaction

--If you don't have an ssh public/private key pair you can create a new one--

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
