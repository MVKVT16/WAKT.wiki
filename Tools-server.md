# Information
WAKT is currently running on a Wikitech tools server. Here follows some tips that we found helpful during the project.
## Specification
Linux Ubuntu 14.04.3  
PHP version 5.5.9
## How to use
### Installation 
* Follow instructions on [Wikitech](https://wikitech.wikimedia.org/wiki/Help:Tool_Labs/Getting_started)
* Be sure to run `chmod -R g+rw ./`
* Add public key for GitHub to folder .ssh on the server (add permission chmod 600 id_rsa)
* Clone git repository

## Update

### FileZilla
A public key certificate needs to be installed and added at Wikitech
* Host: login.tools.wmflabs.org
* Protocol: SFTP
* Logon Type: Interactive
* User: _your username_
How to navigate to the project:
* Enter in Remote site: `/data/project/wakt-beta`

### Git
* log in to the server 
* go to public_html
Enter all the following commands
* `webservice stop`
* `rm -rf *`
* `git fetch`
* `git checkout -- dist`
* `mv dist/* .`
* `rm -rf dist`
* `webservice start`