Welcome to the ADVANCED-ALGORITHMS-TRAVELLING-SALESMAN-PROBLEM wiki!
## BRUTE FORCE APPROACH -TSP
1.  a simple demo with three cities " LYON, PARIS, MARSEILLE " 
2. for the moment let's label each city with a simple character , 'a', 'b', 'c' 
3. let's assume that to go 
 * from _LYON_ to _PARIS_ the weight is **2**,
 * _LYON_-> _MARSEILLE_ the weight is **3**,
 * _PARIS_ -> _LYON_ the weight is **9**,
 * _PARIS_ -> _MARSEILLE_ the weight is **4**,
 * _MARSEILLE_ -> _LYON_ the weight is **2**,
 * _MARSEILLE_ -> _PARIS_ the weight is **1**.
### The result after compiling the program would be as follows: 
`possible paths: [abca, acba] `

`costs for each path :[8.0, 13.0]` 

`the minimal cost to reach your destination is : 8.0`

`the optimal path is : abca `

