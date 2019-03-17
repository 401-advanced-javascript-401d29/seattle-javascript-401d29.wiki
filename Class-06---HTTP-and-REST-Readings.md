HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web. As a web developer, we all must have a strong understanding of this protocol.

HTTP is called a stateless protocol because each command is executed independently, without any knowledge of the commands that came before it. 

HTTP use request/response cycles to communicate. TEXT OVER TCP.

At the heart of web communications is the request message, which are sent via Uniform Resource Locators (URLs).

HTTP verbs such as GET, POST, PUT, and DELETE and used to tell the host what to do with the information it is being sent.

* GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
* POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
* PUT: update an existing resource. The payload may contain the updated data for the resource.
* DELETE: delete an existing resource.

Once a request is made to the server. The server responds with a response code which could mean a variety of different things... See this [link](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)

A RESTful API is an application program interface (API) that uses HTTP requests to GET, PUT, POST and DELETE data.
This is a good resource [link](https://www.youtube.com/watch?v=Q-BpqyOT3a8)

API = Application Program Interface

REST = Representational State Transfer

