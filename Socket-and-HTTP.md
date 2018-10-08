### Sockets and HTTP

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


### Experiments

As a Web server we use [NGINX](https://www.nginx.com/resources/wiki/), a free, open-source, high-performance HTTP server.

In most of the experiments, we will setup a convenient experimental environment employing [docker](https://www.docker.com/) see [[Tools]] for further details

[NGINX sul Docker Hub](https://hub.docker.com/_/nginx/)

`docker run --name ngix4RC -d nginx`

`docker ps`  lists all the running images
 
The code for this part is available [here](https://github.com/andreavitaletti/RC/tree/master/Socket%20and%20HTTP)

Note that the service is running but cannot be accessed from the host. The following script allows us to map the folder in the host machine 
`/home/andrea/Documents/University/...` into the folder in the container `/usr/share/nginx/html` and to **map** the port 80 in the container to the port 8080 of the host.

```
docker run --name ngix4RC -p 8080:80  
-v '/home/andrea/Documents/University/Didattica/RC2018/docker/1. Simple Web Server/some/content':/usr/share/nginx/html:ro
-d nginx
```

Now if put in your browser the localhost:8080 you can finally access the content in `/usr/share/nginx/html`. 

![](img/simple.jpg)

If you need a shell to open a shell in the container, get the container id by `docker ps`  and then 

`sudo docker exec -i -t <container_id> /bin/bash`

Finally, it can be convenient to build new images automatically by reading the instructions from a Dockerfile

`docker build -t some-content-nginx .`

Then you can run the corresponding container by

`docker run --name some-nginx -d -p 8080:80 some-content-nginx`

It is now time to inspect the underlying HTTP flow. To this purpose we will use the protocol analyser  [Wireshark](https://www.wireshark.org/). Remember to filter only http traffic and enjoy. 

![](img/wireshark.jpg)

This tool allows you to inspect at all levels the interaction between the client and the server. Up to know we used "commercial" software, now we aim at implementing our PoC (Proof-of-Concept)of the client and the server. Please note that even if those are only PoC they can effectively interact with "commercial" softwares. Why? Simple, they correctly implement a minimal set of HTTP commands.

### Our HTTP-client PoC (i.e. a browser) ... it works with NGINX

```java
import java.io.*;
import java.net.*;

public class SocketSimpleWebBrowser {
    public static void main(String[] args) 
    	throws IOException {

        Socket echoSocket = null;
        PrintWriter out = null;
        BufferedReader in = null;
        
     
        try {
            echoSocket = new Socket("localhost", 8080);
            out = new PrintWriter(
            	echoSocket.getOutputStream(), true);
            in = new BufferedReader(
            	new InputStreamReader(
                echoSocket.getInputStream()));
        } catch (UnknownHostException e) {
            System.err.println("Don't know about the host");
            System.exit(1);
        } catch (IOException e) {
            System.err.println("Couldn't get I/O for this connection.");
            System.exit(1);
        }

		out.println("GET /index.html HTTP/1.1\r");
		out.println("Host: localhost\r");
		out.println("User-Agent: Mozilla/5.0 (Linux; Android 6.0; Nexus 5 Build/MRA58N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/59.0.3071.115 Mobile Safari/537.36\r");
		out.println("\r");


		String data;

		while ((data = in.readLine()) != null) {
			System.out.println(data);
		}
	

		out.close();
		in.close();
		echoSocket.close();
    }
}
```
### Our HTTP-server PoC (i.e. a web server) ... it works with Chrome

With a little effort let's make it multi thread... 

```java
import java.net.*;
import java.io.*;

public class SimpleWebServer {
    public static void main(String[] args) throws IOException {

        ServerSocket serverSocket = null;
        try {
            serverSocket = new ServerSocket(4444);
        } catch (IOException e) {
            System.err.println("Could not listen on port: 4444.");
            System.exit(1);
        }

        Socket clientSocket = null;
        try {
            clientSocket = serverSocket.accept();
        } catch (IOException e) {
            System.err.println("Accept failed.");
            System.exit(1);
        }

        PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true);
        BufferedReader in = new BufferedReader(
				new InputStreamReader(
				clientSocket.getInputStream()));
        String inputLine;
        

        while ((inputLine = in.readLine()) != null) {
			// https://stackoverflow.com/questions/4758525/carriage-return-and-new-line-with-java-and-readline
			if (inputLine.length() == 0) break;  
				System.out.println(inputLine);                
        }
        
        String message = new String(args[0]);
        
        out.println("HTTP/1.1 200 ok\r\n");
        out.println("<html> \r\n");
        out.println("<head> \r\n");
        out.println("<title> index </title>\r\n");
        out.println("</head> \r\n");
        out.println("<body> \r\n");
        out.println("<p><b>"+message+"</b></p> \r\n");
        out.println("</body> \r\n");
        out.println("</html> \r\n");

        
        out.close();
        in.close();
        clientSocket.close();
        serverSocket.close();
    }
}

```


