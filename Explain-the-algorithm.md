
# Algo Graph algorithm
- isConnected : 
The algorithm initially checks all the vertices that are close to it and sees if they can reach everyone, then the next vertex checks whether they can reach everyone and so on until the last vertex
If every vertex can connect to everyone returns a positive value

- shortestPathDist: Checks the shortest way from apex to apex and returns an int value, where the same value is the trip between edges. The algorithm uses the Diaxtra source algorithm
The algorithm performs the Diaxtra algorithm with some enhancement so that each time it asks who the smallest side is and so updates until it reaches its side this algorithm's complexity is O [N] best case
And at worst it will be O [N^2]

- shortestPath: Checks the shortest way from apex to apex and returns an int value, where the same value is the trip between edges. The algorithm uses the Diaxtra source algorithm, The algorithm returns the short path between a vertex and a vertex when it returns a node_data LIST
The algorithm uses the previous algorithm only to update the route it has passed, then the algorithm reverses all of the route's ribs and repeats the way it passed by the values ​​of the weight of each vertex so that it continues traveling until it reaches its destination vertex and returns the route visited this complex is o[n]

- TSP - travel salesman: The algorithm gets a list of the vertices to pass through, the algorithm returns the shortest way to go through all the vertices, and stay the shortest time from place to place, The algorithm returns a list of vertices that are its overall trajectory
The algorithm initially goes over the first vertex and then looks for a vertex that is closest to it, then uses the short-path algorithm and follows it from the path away when it arrives looking for the next vertex closest to it and so on until visiting the entire list given in the function, the algorithm does it well. O[N] and with poor complications of O[N^2]

# Game Algo:

- checkWhereTheFruit: The function checks where exactly the fruit is on which edge, and returns the same edge
Looking for where the fuel is by its location and checking its side. The algorithm tests this by the Triangle Equality Theorem. The algorithm goes over the fruits and checks if the fruit is on the edge according to the triangle inequality theorem. Then it checks its distance from the first vertex and then checks from the second vertex and checks if its absolute value is equal to the third
The algorithm executes the program with the complexity of O [N]

- findTheNearestBanana :
The algorithm checks each player the fruit that closest to him. The algorithm uses the Dijkstra algorithm to find the shortest distance and returns the edge on which the fruit sits.
The algorithm uses the shortest path algorithm by DIKJASTRA algorithm The algorithm paints each node it passed and updates to the target node the correct path.
The algorithm does this with the complexity of o [n]
To maximize the algorithm, the algorithm also returns the special step by fruit type

- ReturnTheNextID: Returns the next edge the vehicle should reach, the algorithm does this with the help of the two algorithms above, the algorithm executes walking by returning a list from the shortestPath algorithm
The algorithm does this with the complexity of o [n]