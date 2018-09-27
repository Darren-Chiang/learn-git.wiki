##  REST and Restful
REST : Representational State Transfer  

REST is an architectural style that defines a set of constraints to be used for creating web services, and a Web services that conform to the REST architectural style can be called Restful.  
 
Here is an example is use RESTful api and non-RESTful API.   

  | process           | Restful            | non-Restful     |
  | :--------------   | :----------------  | :-------------- |
  | Get users data    | /GET /users        | /getAllUsers    |
  | Get user data     | /GET /user/1       | /getUser/1      |
  | Add user          | /POST /user        | /createUser     |
  | Update user data  | /PUT /user/1       | /updateUser/1   |
  | Delete user       | /DELETE /user/1    | /deleteUser/1   |   


The difference between RESTful and non-RESTful api is that restful api use HTTP protocol to reach
* Simple and clear resource URI  
* Make good use of HTTP Verb to operations on resources


The best way to understand the RESTful architecture is to understand what the phrase Representational State Transfer means.

* Resources :  
"Resource" is an entity on the network, it can be a text, a picture, a song, even it can be a service. You can link to it with a URI.

  http://wsfdl.com/architecture/2017/02/28/%E7%90%86%E8%A7%A3_Restful_API.html  

* Identification of resources :  
Unified interface(Restful API) is the most important feature of REST architecture. The core concept of a unified interface is resources. Everying which you can name can be called resource, like a text, an image, or even a service.  

* Manipulation of resources through representations :  
Representation is expression of the resource. For example the representation of image resource can be JPEG.

* Self-descriptive messages:  
  Use standard methods (such as HTTP methods) and media types (such as HTTP content types) to represent the type of operation.    

* Hypermedia as the engine of application state :  
The state of the application is determined by the request, that is, the client changes the state of the application by sending a request.

* Resources and Resource Identifiers - 

    All Entities in the REST system architecture are identified and defined using globally unique Resource Identifiers.  
  
* Representations - Representations to indicate the current state of this resource.  


## Architectural constraints
  There has six guiding constraints define a RESTful system.  

* **Client–server architecture**  
  The principle of the client-server constraints is the separation of concerns. Separating the user interface concerns from the data storage concerns.  A client is a trigger process; a server is a reaction process. The client sends a request to trigger a response from the server. A server is usually a process that never ends, usually serving multiple clients.  

  ![image](https://ghe.int.vertivco.com/storage/user/524/files/b33773a8-c198-11e8-8c64-3e0ae5447bfd)  

* **Statelessness**  
  Each request from client to server must contain all of the information necessary to understand the request, and cannot take advantage of any stored context on the server. Session state is kept entirely on the client.  

  P.S. Stateful: e.g.If I want to buy something on the website, and I don't log in the website, the website will let me buy anything, It's mean the server retain the status. What is different between Stateful and Stateless?  

  ![image](https://ghe.int.vertivco.com/storage/user/524/files/f08d746e-c198-11e8-8c24-bda315285ae7)  

* **Cacheability**  
  A cache acts as a mediator between client and server in which the responses to prior requests can, if they are considered cacheable, be reused in response to later requests that are equivalent and likely to result in a response identical to that in the cache if the request were to be forwarded to the server.   

  ![image](https://ghe.int.vertivco.com/storage/user/524/files/23bfe308-c199-11e8-8222-77c35a1cc27b)  

* **Uniform interface**  
  The uniform interface constraint is fundamental to the design of any REST service. It simplifies and decouples the architecture, which enables each part to evolve independently.  

  ![image](https://ghe.int.vertivco.com/storage/user/524/files/9201398a-c0f3-11e8-90b3-f09f4f636836)

* **Layered system**  
  Layered system style allows an architecture to be composed of hierarchical layers, restricting knowledge of the system to a single layer.  
  Layered system client can not ordinarily tell whether it is connected directly to the end server, or to an intermediary along the way. For this reason, intermediary servers can improve system scalability, load blancing, providing shared caches, and enforce security policies.

  ![image](https://ghe.int.vertivco.com/storage/user/524/files/1eb49c82-c0f4-11e8-8f86-4cfe58398f54)


* **Code on demand**  
  A client component knows how to access a set of resources, but doesn't know how to process them. It sends a request to a remote server for code that processes the resource, receives the code, and then executes the code locally.

  ![image](https://ghe.int.vertivco.com/storage/user/524/files/4629e6b4-c0f4-11e8-82ae-2a7723502bdc)


## Applied to Web services  
Web service APIs that adhere to the REST architectural constraints are called RESTful APIs. HTTP-based RESTful APIs are defined with the following aspects:  
* a base URL, such as ```http://api.example.com/resources```; 
* a media type that defines state transition data elements;
* standard HTTP methods (e.g. GET, PUT, POST, PATCH, and DELETE );   

    | Method   | Description                                                        | safe & idempotent   |
    | :------- | :----------------------------------------------------------------  | :------------------ |
    | GET      | Retrieve a resource                                                | safe & idempotent   |
    | POST     | Create a new resources                                             |                     |
    | PUT      | Update an existing resources, it can also create                   | idempotent          |
    | PATCH    | Request only needs to contain the changes to the resource, not the complete resource  |  |
    | DELETE   | Delete a resource                                                  | idempotent          |  

    safe : Intended only for information retrieval and should not change the state of the server.  
    idempotent : The status of the resource is the same whether the process is one or more times.  




## Reference
https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm

https://ghe.int.vertivco.com/yuhsu/Git_Learn2/wiki/RESTful  

http://www.infoq.com/cn/articles/understanding-restful-style/#anch131302  

https://blog.toright.com/posts/725/representational-state-transfer-%E8%BB%9F%E9%AB%94%E6%9E%B6%E6%A7%8B%E9%A2%A8%E6%A0%BC%E4%BB%8B%E7%B4%B9-part-i-%E5%BE%9E%E4%BA%86%E8%A7%A3-rest-%E5%88%B0%E8%A8%AD%E8%A8%88-restful%EF%BC%81.html  

http://www.looah.com/source/view/2284


