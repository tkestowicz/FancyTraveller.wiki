### **Problem description:**

The main problem is to find the shortest way from one city to another. The objective function is a kind of function which is responsible for describing the cost of distance between chosen cities according to a single distance defined between each pair of two cities. The process optimization decreases the cost of the travelled distance. Cost is measured with kilometers. Computational complexity depends on the number of cities and distances between them.

**Business Requirements:**

- User is able to choose startup city
- User is able to choose destination city
- User is able to choose which city to skip
- User is able to see the calculated way in Google Maps

### **Solution:**

The project is based on the greedy algorithm - _Dijkstra's algorithm_ - which allows to find the shortest way between chosen cities. 

Here is a sample graph (all cities are connected in both directions - in real life it is a normal situation, in graphs it is not):

![3 cities](http://mjedrzejewski.files.wordpress.com/2013/11/dijkstra1.png)

The distances are:

- between 1 and 2 -> 4 km
- between 1 and 3 -> 2 km
- between 2 and 3 -> 1 km

We need to move from city number 1 to city number 2. We take 2 possibilities into consideration:
- first -> we move directly from city 1 to 2 with edge cost of 4
- second -> we move from city 1 to 2 with a "stamp" in city 3. The full cost is 3

Customer can see the difference between two solutions. In this case direct route is longer than indirect.

Let's look into another example (now, there is only a way from 3 to 1, there is no way from 1 to 3)

![3 cities, one direction between 1 and 3](http://mjedrzejewski.files.wordpress.com/2013/11/dijkstra2.jpg)

The distances are:

- between 1 and 2 -> 4 km
- between 3 and 1 -> 2 km
- between 2 and 3 -> 1 km

We need to move from city number 1 to city number 2. We take only 1 possibility into consideration:
- first -> we move directly from city 1 to 2 with edge cost of 4
- we can not move indirect through the 3 city, because there is no available way.

Customer can only choose the direct way.

### **Prototype:**

We have designed the first prototype, which shows the main UI up to the business requirements.

![Main UI](http://mjedrzejewski.files.wordpress.com/2013/11/3254987.png)
