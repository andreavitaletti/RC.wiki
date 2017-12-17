All you need to know on sockets and communication can be found in the Java Tutorial on 
[What Is a Socket?](https://docs.oracle.com/javase/tutorial/networking/sockets/definition.html)

In a sentence: 

> A socket is one endpoint of a two-way communication link between two programs running on the network. A socket is bound to a port number so that the TCP layer can identify the application that data is destined to be sent to. An endpoint is a combination of an IP address and a port number. Every TCP connection can be uniquely identified by its two endpoints. That way you can have multiple connections between your host and the server.

We explore sockets implementing the HTTP protocol using the JAVA language. 

As already observed, a protocol is a controlled sequence of messages that is exchanged between two or more systems to accomplish a given task. 

Protocol specifications define this sequence together with the format or layout of the messages that are exchanged

In HTTP a client makes a request, characterized by a method, as depicted in the following figures.

![](img/http_request.png)

![](img/http_methods.jpg)

The server responds to the request specifying the nature of the response with a status code.

![](img/http_response.png) 

![](img/http_status_code.jpg)


Our first goal is to implement a basic Web Server over sockets capable to interact with a state-of-the-art Web Browser (e.g. Chrome or Firefox). Next, we will implement a Web Client capable to interact with a state-of-the-art Web Server.

As a Web server we use [NGINX](https://www.nginx.com/resources/wiki/), a free, open-source, high-performance HTTP server, supporting the [PHP](http://php.net/) server scripting language.

In most of the experiments, we will setup a convenient experimental environment employing [docker](https://www.docker.com/)

![](img/docker.jpg)

Docker implements a containerization solution, namely allows the existence of multiple isolated user-space instances named containers providing all the necessary visualized infrastructure to run a specific application and/or service.


[NGINX PHP on DOCKER](https://hub.docker.com/r/richarvey/nginx-php-fpm/)

```
# Everything you will put into <<a local directory in the host> will be mapped into /var/www/html
sudo docker run -p 80:80 -v '<<a local directory in the host>':/var/www/html -d richarvey/nginx-php-fpm

# Assuming you are using the code/Socket and HTTP/test dir in our git code

sudo docker run -p 80:80 -v /Socket and HTTP/test:/var/www/html -d richarvey/nginx-php-fpm


docker ps
docker inspect fac0e279e9a4

sudo docker exec -i -t fac0e279e9a4 /bin/bash
```

1. http://localhost/index.html
2. ```mv index.html index1.html``` 
3. http://localhost/index.html 
4. http://localhost/index.php
5. http://localhost/post_form.html
6. http://localhost/get.php?name=pippo&email=pluto

```
telnet localhost 80

GET /index.html HTTP/1.0
```
Remin double \r\n\r\n to conclude the http request
