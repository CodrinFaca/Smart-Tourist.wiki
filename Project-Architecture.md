The project will be organized as a server application having two client types ( a web client and a Android mobile application).

The server is a multi-layer ASP.NET MVC application, as described below: 

* The Domain Layer - will be used to describe the business model. It will contain the definitions of the entities
* The Data Layer - will be used to communicate with a MS SQL database. This is managed by Entity Framework, in it's Code-First variation
* The Application Layer - will expose the application logic. This is where the services can be found.
* The Web (Client) Layer - will contain the front-end and the web API.