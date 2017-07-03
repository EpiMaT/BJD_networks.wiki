Our goal is to use BJD matrix to generate an aged  bipartite network which is changing through time. 
Each node in the network has four attributes: age, gender,  degree,  primary_partner, and avg_cont.
age: an integer which is age of the node.
gender: 0 (male, or lower nodes) or 1(female, or upper nodes)
degree: an integer which is the number of neighbors for each node.
primary_partner: a  node label which is the main neighbor of the node, that is they always stay each others neighbor. We only define primary_partner for lower nodes (males).
avg_cont: is a vale in domain [0,1] which is the average sex per partner per unit time (unit time is day).