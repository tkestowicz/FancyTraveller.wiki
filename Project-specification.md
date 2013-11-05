## Non-functional requirements
1. Web application written in C# with ASP.NET MVC 4.
2. Data should be stored in one of these NoSQL databases: MongoDB (preffered), CouchDB, RavenDB.
3. Bootstrap3 library (or similar) should be used for User Interface layer.
4. Use Ninject DI container for MVC application.
5. Use Automapper for Model<-->ViewModel mapping.
6. Use Zumi API (http://www.zumi.pl/api/strefa-developera/) or Google Maps API (https://developers.google.com/maps/documentation/javascript/) to mark the route on a map.
7. Use xUnit and Moq for unit and integration tests.
8. The solution deployed to IIS7 or IIS8 server.
9. Development under Visual Studio 2012.
10. Tracing the shortest route should be done using Dijkstra algorithm.
11. Knowledge base for the algorithm should contain data with average distances between cities in Poland or/and countries/cities in the whole EU. 

## Functional requirements
1. A user should be able to find the shortest route between points A and B.
2. A user can provide points which should be omitted by the algorithm.
3. The route returned by the application should be drawn on a map.