
Step 1: Adding Jessie-backports to apt config
Add the following lines to /etc/apt/sources.list

# jessie-backports allows newer software to be installed
deb http://http.us.debian.org/debian/ jessie-backports main
deb-src http://http.us.debian.org/debian/ jessie-backports main
Step 2: Update apt
Update apt to refresh the packages with the backports.

apt-get update
Step 3: Install Java
Install Java from the backports package list.

apt-get install -t jessie-backports openjdk-8-jre openjdk-8-jre-headless
Install DCEVM
If you need to, you can install DCEVM openjdk-8-jre-dcevm which allows Java code to be reloaded while running. Please note that DCEVM is not required to run Java applications.

apt-get install openjdk-8-jre-dcevm
Step 4: Verify installation
Use the below command to verify that Java is installed:

java -version
The output should resemble the following: