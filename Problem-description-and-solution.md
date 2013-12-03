### **Problem description:**

The main problem is to find the shortest way from one city to another. The process optimization decreases the cost of the travelled distance. Cost is measured with kilometers. Computational complexity depends on the number of cities and distances between them.

![objective function](http://mjedrzejewski.files.wordpress.com/2013/12/objective-function.png)[1]

(...)_The objective is to find the shortest path from a given city h, called home, to a given city d, called destination. The length of a path is assumed to be equal to the sum of the lengths of the links between consecutive cities on the path. With no loss of generality we assume that h=1 and d=n. So the basic question is: what is the shortest path from city 1 to city n?_

_To be able to cope easily with situations where the problem is not feasible (there is no path from city 1 to city n) we deploy the convention that if there is no direct link from city i to city j then D(i,j) is equal to infinity. Accordingly, should we conclude that the length of the shortest path from node i to node j is equal to infinity, the implication would be that there is no (feasible) path from node i to node j._ 

_Observe that subject to these conventions, an instance of the shortest path problem is uniquely specified by its distance matrix D. Thus, this matrix can be regarded as a complete model of the problem._

_As far as optimal solutions (paths) are concerned, we have to distinguish between three basic situations:_

*  _An optimal solution exists._
*     _No optimal solution exits because there are no feasible solutions._
*     _No optimal solution exists because the length of feasible paths from city 1 to city n is unbounded from below._

_Ideally then, algorithms designed for the solution of shortest path problems should be capable of handling these three cases._(...) [2]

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

### **References:**
[1] [http://etacar.put.poznan.pl/piotr.sawicki/Dydaktyka/Zstd/Prezentacje/Probl_siec_cz1.pdf](http://etacar.put.poznan.pl/piotr.sawicki/Dydaktyka/Zstd/Prezentacje/Probl_siec_cz1.pdf)

[2] [http://www.ms.unimelb.edu.au/~moshe/620-261/dijkstra/dijkstra.html](http://www.ms.unimelb.edu.au/~moshe/620-261/dijkstra/dijkstra.html)