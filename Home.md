## Welcome to the yandere wiki!
### About:
yandere is a project for managing a server through browser by using a REST API.

### For using:


1) put yandere-0.1.0.jar file to /var/www/html folder


If you don't want to compile the project, then you can get working yandere-0.1.0.jar from [https://github.com/mandzeete/yandere/blob/master/backup/build_2018_06_23_14_44_03/yandere-0.1.0.jar](https://github.com/mandzeete/yandere/blob/master/backup/build_2018_06_23_14_44_03/yandere-0.1.0.jar)

2) add to /etc/rc.local file following lines (before "exit 0"):


```
ufw delete allow 8080
ufw allow 8080
java -jar /var/www/html/yandere-0.1.0.jar &
```

3) restart the server

As rc.local is started by root, then it runs yandere also with root rights. You don't need sudo rights to use the API.

POST requests should be in JSON format:
```
{
  "Action": "normalCommand",
  "Data": "whoami"
}
```
where "Action" defines the type of request (for commands you need "normalCommand") and into the "Data" you can write your Linux command.


API listens for requests at http://serverIP:8080 address.
### Requirements
apache2 and java must be installed in the server.