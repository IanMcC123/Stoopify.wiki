**This page documents the proper workflow for git as collectively established by our team.**

### Git Setup

Ensure Git is downloaded on yourr machine. Refer to the [downloads](https://git-scm.com/downloads) page for reference. Download the applicable version according to your operating system. Once you have downloaded and installed, open a terminal and confirm that it has been properly installed with ```git --version```. 

- To get the latest development version via Git if it is already installed, use 
  - ```git clone https://github.com/git/git```.

- If VS Code is open during download, restart the application to recognize newly installed Git. 

- Open a new terminal and log into git using the following commands:
  - Add username - ```git config --global user.name "Your-User-Name"```
  - Add email - ```git config --global user.email "Your-Email"```
  - Confirm username - ```git config user.name```
  - Confirm email - ```git config user.email```

- Once you have confirmed your username and email have been properly configured, ```cd``` into a directory where you woudl like your Stoopify repo to live locally. When you have reached that directory on your machine, simply execute 
  - ```git clone https://github.com/IanMcC123/Stoopify.git```
  - This command will provide you with the most up to date main branch of the stoopify repo for working purposes.

### Branches

TODO - Ian

### Merge Requests

TODO - Ian