### Bipartite Network Generation

#### Definitions
*bipartite*, a bipartite network can have its nodes put into two groups, where there are no edges within a group.  we call these upper and lower and nodes.

*BJD--bipartite joint degree matrix*, M by N matrix, the entries E_{m,n}, are how many upper nodes of degree m have edges with lower nodes of degree n.

*gender*, {0,1}, this is the bipartite identifier, for our version, males are the lower node, females are the upper nodes.

*degree*, (1..), an integer which is the number of neighbors for each node.


*avg_cont*, [0,1], the average count of transmissible events (sex) per partner per unit time (unit time is day).

### Network Generation

Types of generation for a Bipartite network that exactly matches a given BJD
 - Random (how we choose edge/node matters, as we've seen; there are many ways to randomly generate)
 - set some edges as 'Primary', and don't change them.  dynamically change all other edges
 - 'grouped' by property (such as age)

1. The first step is generating the background bipartite network  (the network at time 0). The function **Generate_Aged_Network.py**  get the BJD matrix and a method of generation and assigns a network.This network has a soft age condition, which means nodes and half of their neighbors have age difference of at most 2 years.
2. In  the next step, we choose primary partners for lower nodes (men) based on their age and their partner’s age and degree, these primary partners are kept forever, the rest are casual partners whom are changed in the next time step (6 month later) , the script **find_primary_partners.py**  get the network from previous step and give it back with  nodes assigned primary partners, which means it adds the primary_partner attributes.
3. The generated network is kept for 6 months, after 6 months nodes are changing their casual (non-primary) neighbors. The script **Next_Aged_Net.py** get the current network and changes all its edges. To find new  neighbors for a typical node **x**, the code Next_Aged_Net.py looks at the proper nodes with the minimumum distance to it, and try to find new neighbors from them, that is first it look at nodes with distance 3 to find new neighbors, if there was nothing it  looks at the nodes with distance 5 and so on so forth. Therefore, Next_Aged_Net.py ends up with a new network with the same degree and joint-degree distribution as previous network.
4. The generated network in step 3, changes all neighbors including primary neighbors. However, our goal is to keep primary neighbors(primary_partner for each node is part of its property and is not changing over time). the goal of **Rewire_2_keep_Primary.py** is to rewire some of the edges in network to keep primary neighbors: the code look at the primary partner of each lower node, if it is its neighbors does nothing, but if it is not its neighbor the code rewire some edges to make it its neighbor.

### Primary Partner Network

#### Definitions 
*primary_partner*, node_id, a node label which is the main neighbor of the node, that is they always stay each others neighbor.  We only define primary_partner for lower nodes (males).

### Aged Network
#### Definitions 
*age*, (15..), an integer which is age of the node.

Generating networks can follow many rules.  We always assume BJD is fixed.  You can bias edge/node choice in many ways (paper).

Our goal is to use BJD matrix to generate an aged  bipartite network which is changing through time. 
Each node in the network has four attributes: age, gender,  degree,  primary_partner, and avg_cont:
