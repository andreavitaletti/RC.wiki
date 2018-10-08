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

In most of the experiments, we will setup a convenient experimental environment employing [docker](https://www.docker.com/) see [[Tools]] for further details

[NGINX sul Docker Hub](https://hub.docker.com/_/nginx/)

``` docker run --name ngix4RC -d nginx ```

``` docker ps ``` lists all the running images

Note that the service is running but cannot be accessed from the host. The following script allows us to map the folder in the host machine 
`/home/andrea/Documents/University/Didattica/RC2018/docker/1. Simple Web Server/some/content` into the folder in the container `/usr/share/nginx/html` and to **map** the port 80 in the container to the port 8080 of the host.

``` docker run --name ngix4RC -p 8080:80 -v '/home/andrea/Documents/University/Didattica/RC2018/docker/1. Simple Web Server/some/content':/usr/share/nginx/html:ro -d nginx ```

Now if put in you browser the localhost:8080 you can finally access the content in /usr/share/nginx/html that is mapped into /home/andrea/Documents/University/Didattica/RC2018/docker/1. Simple Web Server/some/content

If you need a sheel to open a shell in the container, get the container id by ``` docker ps ``` and then 

```sudo docker exec -i -t <container_id> /bin/bash```

Finally it can be convenient to build new images authomatically by reading the instructions from a Dockerfile

```docker build -t some-content-nginx .```

Then you can run the corresponding container by

```docker run --name some-nginx -d -p 8080:80 some-content-nginx```
