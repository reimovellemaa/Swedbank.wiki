## NB! All commands are written in server terminal
## 1. Make sure Java SE 8 or newer is running on server. (Needed for Tomcat 9)
* Write `java -version` in server terminal 
## 2. Download Tomcati pacakge to server
* Change directory to opt `cd /opt`
* Download package to server `wget http://www-us.apache.org/dist/tomcat/tomcat-9/v9.0.0.M18/bin/apache-tomcat-9.0.0.M18.tar.gz`
* Make it to a file `tar xzf apache-tomcat-9.0.0.M18-src.tar.gz`
* Put it into separate directory `mv apache-tomcat-9.0.0.M18-src tomcat9`
## 3. Configure environment variables
* `echo "export CATALINA_HOME="/opt/tomcat9"" >> /etc/environment`
* `echo "export JAVA_HOME="/usr/lib/jvm/java-8-..."" >> /etc/environment`
* `echo "export JRE_HOME="/usr/lib/jvm/java-8-.../jre"" >> /etc/environment`
* `source ~/.bashrc`
## 4. Setup user accounts
* `sudo nano $CATALINA_BASE/conf/tomcat-users.xml`

* and add the following lines between the <tomcat-users> and </tomcat-users> open and close tags:

* `<!-- user manager can access only manager section -->`
* `<role rolename="manager-gui" />`
* `<user username="manager" password="_SECRET_PASSWORD_" roles="manager-gui" />`

* `<!-- user admin can access manager and admin section both -->`
* `<role rolename="admin-gui" />`
* `<user username="admin" password="_SECRET_PASSWORD_" roles="manager-gui,admin-gui" />`
## 5. Running
* `cd /opt/tomcat9/bin/`
* `./startup.sh`
* if _Catalina.sh not found_ `chmod +x catalina.sh`

http://www.linuxtechi.com/install-apache-tomcat9-centos7-rhel7-ubuntu16-04/