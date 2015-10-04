## Configuring the WM Project Development Environment (WIP)

     1. Installing Docker Client on Windows or Linux Environment
     2. Pulling the Docker Image from Docker Hub 
     3. Connect to GitHub as yourself 
     4. Pulling Repository/Latest code from GitHub
     5. Pushing/Committing your changes to GitHub 
     6. Creating New Docker Images from Base Ubuntu Image (Admin Feature,
        Use with Caution)

### 1. Installing Docker Client on Windows or Linux Environment

[Docker Toolbox](https://www.docker.com/toolbox) allows you to install either on your windows or linux laptop the Docker Tools that would be required to work with containers. Please follow the instructions to install this. Once we have them, starting the "Docker Quickstart Terminal" from windows configures an Oracle Virtualbox VM (which will be out base Linux VM to work with any other containers). [Windows Install Instructions](http://docs.docker.com/windows/step_one/) captures this quite well.


### **Setting Up Git Hub on Ubuntu**

[Setting up GitHub on Ubuntu Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04#how-to-set-up-git) is a good starter. Once this is done, it helps to pull the source code into your local repository. A simple screen shot is attached below:

### 4. Pulling Repository/Latest code from GitHub

![Session Screen Shot Pulling GitHub Code from Repo Into the Container](https://cloud.githubusercontent.com/assets/14937992/10267895/f683fdb8-6ac3-11e5-944b-590e556c9e99.png)

Once you pull the repository onto your local container, you could configure the git to know where
your remote server is by issuing these commands below. This creates an alias called "wmrepo".
![Setup the GitHub Remote Repository Alias Name](https://cloud.githubusercontent.com/assets/14937992/10267967/f2857810-6ac6-11e5-9a69-aaa1b5a42aa5.png)

### 5. Pushing/Committing your changes to GitHub 
Session showing GitHub Commit & Code coming into GitHub Repo is included below.
![Session Screenshot with Comments](https://cloud.githubusercontent.com/assets/14937992/10268059/798bb1a0-6aca-11e5-80b9-3700254d079d.png)

### 6. Creating New Docker Images from Base Ubuntu Image (Admin Feature/Use with Caution)
![Creating a Docker Image from a Base Image Screenshot](https://cloud.githubusercontent.com/assets/14937992/10268171/3b8f572c-6ace-11e5-8939-b8959ac22008.png)