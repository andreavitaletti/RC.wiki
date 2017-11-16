The purpose of this material is to provide a step-by-step overview of some of the main techniques employed in modern network application and services. The focus here is on the Application Layer of the [Internet Protocol Suite](https://en.wikipedia.org/wiki/Internet_protocol_suite), so we assume that the reader is familiar with the main concepts of the link, network and transport layers.

## [Sockets](Socket)

The first step to build a network application is the ability to establish a communication between two nodes. The endpoints of such communications are [sockets](Socket) and are used

> for sending or receiving data at a single node in a computer network [wikipedia](https://en.wikipedia.org/wiki/Network_socket).

![](img/socket2.jpg)

Sockets allow us to send and receive data over TCP, while DatagramSockets are employed for UDP.

## [HTTP](HTTP)

Once we know how to send and receive data we need a protocol, namely a set of rules and conventions to structure the communication between the nodes. Indeed, it is not sufficient for the initiator to send the data, such data have to be understood by the responder. Similarly, the initiator needs to understand the possible answer provided by the responder. This is roughly the purpose of a protocol, namely the specification of the interactions between the communicating entities.  

Among the protocols at application layer, we will focus on [HTTP](HTTP), the main protocol for the World Wide Web. This is a classical example of a Client/Server. The Client initiate the communication requesting a service to the Server that reply granting/denying access to the requested service. In HTTP the requested service is usually related to the management of a resource identified by an URL.

![](img/http.jpg)

## Application Server: [NodejS](https://nodejs.org/en/)

## REST: [Express](https://expressjs.com/)

## Authentication and Authorization: Oauth and Password

## Messaging: AMQP

## Microservices: Seneca

## IoT

### DEaling with constraints: COAP and MQTT

## Data streaming: Kafka

## PaaS: Dokku
