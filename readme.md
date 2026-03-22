
REST (Representational State Transfer) is an architectural style used for designing networked applications. It relies on a stateless, client-server communication protocol, almost always HTTP.

Resources: In REST, everything is a "resource" (e.g., a user, a post, a product) identified by a unique URL.
Statelessness: Each request from a client to a server must contain all the information needed to understand and process the request.
Uniform Interface: It uses standard HTTP methods to perform actions on resources. 
medium.com
2. CRUD Operations
CRUD stands for the four basic operations you can perform on a database. In a RESTful API, these map directly to HTTP Methods:

Operation	HTTP Method	Description
Create	   POST	 Sends data to the server to create a new resource.
Read	GET	   Retrieves data from the server (e.g., fetching a list of items).
Update	PUT / PATCH	Updates an existing resource on the server.
Delete	DELETE	Removes a specific resource from the server