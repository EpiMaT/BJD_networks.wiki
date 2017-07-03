Definitions:
* **bipartite**

    a bipartite network can have its nodes put into two groups, where there are no edges within a group.  we call these upper and lower and nodes.

* **BJD** - bipartite joint degree matrix

    M by N matrix, entries, E_{m,n} are how many upper nodes of degree m have edges with lower nodes of degree n


Generating networks can follow many rules.  We always assume BJD is fixed.  You can bias edge/node choice in many ways (paper).
* Aged_Network

Our goal is to use BJD matrix to generate an aged  bipartite network which is changing through time. 
Each node in the network has four attributes: age, gender,  degree,  primary_partner, and avg_cont:


age: an integer which is age of the node.


gender: 0 (male, or lower nodes) or 1(female, or upper nodes)


degree: an integer which is the number of neighbors for each node.


primary_partner: a  node label which is the main neighbor of the node, that is they always stay each others neighbor. We only define primary_partner for lower nodes (males).


avg_cont: is a vale in domain [0,1] which is the average sex per partner per unit time (unit time is day).

### # * Network Generation:

