# How to save your times by using jenkins and github
> This essay is used to recording steps to setup a automated deployment environment and assuming you have a little knowledge about bash, git, docker and etc. By the way, following content is based on `Windows 10 Professional Operating System`.
## Now let's begin.
### 1. Use docker to activate a server to host jenkins
  > 1. How to install docker, please refer to [docker](https://www.docker.com/).
  > 2. After forward step, run docker machine and execute that command `docker pull keisei77/jenkins`. Then `docker images` will show the images we have already downloaded.
  > 3. Run jenkins by pasting the following command:  
       `docker run -p 8080:8080 -p 50000:50000 -v f:/repositories/jenkins:/var/jenkins_home keisei77/jenkins`  
       Then docker will create a container and expose 8080, 50000 port and will mount the `f:/repositories/jenkins` folder with docker host `/var/jenkins_home`, [see more detail here](https://github.com/jenkinsci/docker).
  > 4. Type your server ip with port `8080` at browser address bar then press `Enter` key.
### 2. Setup jenkins configuration
  > 1. At first, we might need to copy the password from `f:/repositories/jenkins/secrets/initialAdminPassword` and paste it in the textbox.  
    Tip: if we want to get that password in docker container, we need `docker exec -it {your_container_Id/name} /bin/bash` then `cd /var/jenkins_home/secrets && cat initialAdminPassword`
  > 2. Then install suggested plugins or select your plugins customly and create your own account.
  > 3. Before next config, we need add `GitHub plugin`, `NodeJS Plugin` and `Publish Over SSH` plugins.
### 3. Config specified plugins
  * Fulfill fields of `Publish over SSH` and `GitHub` respectively.
  * Add auto generated token credentials for your account at system credentials management.
### 4. Config specified task
  > 1. Add your github's repository url , credentials and branch to fetch code.
  > 2. Select `Send files or execute commands over SSH after the build runs` then write specified shell commands at `Exec command` field.
## At last, congratulations to you!
One more thing, if your are confused about something, please contact me with <a href="mailto:keisei.jia@gmail.com">keisei.jia@gmail.com</a>.