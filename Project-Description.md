# **Project Description**:
To design the basic network model presented in “An Application to Network Design” with the below mentioned inputs and outputs.
### INPUT: 
•	N: number of nodes = 20  
•	bij: the traffic demand values between pairs of nodes.  
•	aij:  the unit cost values for the potential links.  
•	k: is a parameter that will change in the test cases.  
•	For generating the bij values, 10-digit student ID is taken and repeated 2 times to obtain a 20-digit number. For example, if the student ID is 0123456789, then after repetition it becomes 01234567890123456789. d1, d2, . . ., d20 denote the individual digits in this 20-digit number. Then the value of bij is computed by the formula bij = | di − dj|.  
•	For generating the aij values, do the following. For any given i, pick k random indices j1, j2,....jk, all different from each other and from i. Then set aij1 = aij2 = .....= aijk = 1 and set aij = 100, whenever j != j1,... jk. Carry out this independently for every i.  
•	k = 3,4,…,14. For each run new random  aij  values are generated.  

### OUTPUT:
The program will generate a network topology with capacities assigned to the links, according to the shortest path based fast solution method. It generates total cost and density of the network for each k value. The following graphs will be shown after the program output:
•	Graph of total cost vs k
•	Graph of Density vs k
•	Network Topologies for k=3, k=8, k=14.

# **Program structure**:
1.	Firstly, we get the number of nodes that is, N = 20 and loop through values of k which will change from 3 to 14. I am using a loop for k from 3 to 14 to print out the results for each value of k. Then, the values are generated for aij and bij as per the project description.
•	Generating aij: For generating the aij values, do the following. For any given i, pick k random indices j1, j2,....jk, all different from each other and from i. Then set aij1 = aij2 = .....= aijk = 1 and set aij = 100, whenever j != j1,... jk. Carry out this independently for every i.
•	Generating bij: For generating the bij values, 10-digit student ID is taken and repeated 2 times to obtain a 20-digit number. For example, if the student ID is 0123456789, then after repetition it becomes 01234567890123456789. d1, d2, . . ., d20 denote the individual digits in this 20-digit number. Then the value of bij is computed by the formula bij = | di − dj|.
2.	Once, the values are generated for aij and bij , the network is designed based on the fast solution method.
3.	At first, minimum cost path between every pair of nodes is calculated with edge weights aij. Floyd Warshall Algorithm is used to find minimum cost path between every pair of nodes. 
4.	After that, the capacity of all the links are set as below: The capacity of link (i,j) is set to the sum of those bkl values for which (i,j) is on the min cost path found for k,l.
5.	Then, at last the optimum cost and the density of the network are calculated.
6.	Just to test the code for its correctness, I also printed the link capacity matrix to use it for drawing the topology. If (i,j) entry is non zero then there is a link between (i,j) else there is no link. The code for this is commented as its output is not required to show for the project.
7.	Also, the values of optimum cost and density is used to draw graphs with the corresponding k values to show how these parameters depend on k.

# **Floyd Warshall Algorithm**:
Floyd-Warshall algorithm is a procedure, which is used to find the shorthest (longest) paths among all pairs of nodes in a graph, which does not contain any cycles of negative length. The main advantage of Floyd-Warshall algorithm is its simplicity.
Floyd-Warshall algorithm uses a matrix D0 of lengths as its input. If there is an edge between nodes i and j, than the matrix D0 contains its length at the corresponding coordinates. The diagonal of the matrix contains only zeros. If there is no edge between edges i and j, than the position (i,j ) contains positive infinity. In other words, the matrix represents lengths of all paths between nodes that does not contain any intermediate node.
In each iteration of Floyd-Warshall algorithm is this matrix recalculated, so it contains lengths of paths among all pairs of nodes using gradually enlarging set of intermediate nodes. The matrix D1, which is created by the first iteration of the procedure, contains paths among all nodes using exactly one (predefined) intermediate node. D2 contains lengths using two predefined intermediate nodes. Finally the matrix Dn uses n intermediate nodes.
Asymptotic Complexity: O(|N|3); where N is the number of nodes in the graph
## PSEUDO CODE:
1 let dist be a |V| × |V| array of minimum distances initialized to ∞ (infinity)  
2 for each vertex v  
3    dist[v][v] ← 0  
4 for each edge (u,v)  
5    dist[u][v] ← w(u,v)  // the weight of the edge (u,v)  
6 for k from 1 to |V|  
7    for i from 1 to |V|  
8       for j from 1 to |V|  
9          if dist[i][j] > dist[i][k] + dist[k][j]   
10             dist[i][j] ← dist[i][k] + dist[k][j]  
11         end if  

Let n be |V|, the number of vertices. To find all n2 of shortestPath(i,j,k) (for all i and j) from those of shortestPath(i,j,k−1) requires 2n2 operations. Since we begin with shortestPath(i,j,0) = edgeCost(i,j) and compute the sequence of n matrices shortestPath(i,j,1), shortestPath(i,j,2), …, shortestPath(i,j,n), the total number of operations used is n · 2n2 = 2n3. Therefore, the complexity of the algorithm is Θ(n3).
 

