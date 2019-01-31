**Create new centralized repo**

On target server:
***

* useradd git su - git

* mkdir .ssh && chmod 700 .ssh

* cat >> .ssh/authorized_keys Our public keys here

* Control+D out when done chmod 600 .ssh/authorized_keys

* useradd -s /usr/bin/git-shell git 
* mkdir -p /srv/git 
* chown -R git.git /srv/git #ensure this ownership is done.

* cd /srv/git 
* usermod -G git kaloong

* git init --bare --share=group xxx.git 
* chown -R git.git /srv/git/xxx.git

  #Once the ownership of repo is set, the repo is now ready to be cloned to your client machine. Add new stuff to git

**On client**
***

* cd mydata_folder
* git init
* git add .
* git commit -m "First commit"
* git remote add origin kaloong@repo.mihome.lab:/srv/git/xxx.git 
#Ensure that xxx.git has been created on the centralised server. 
* git pull origin master git push -u origin master

**To clone onto client**
***

* git clone kaloong@repo.mihome.lab:/srv/git/xxx.git mi 
  or 
* git clone git@repo.mihome.lab:/srv/git/xxx.git
