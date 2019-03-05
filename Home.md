#  Techniques for Drawing Large Graphs Based on Connectivity
In this project the visualization of large graphs was studied through an innovative study founded on visualization techniques that are based on the connectivity of the graph.

## Try and read about it:
* Illustrative Video: https://youtu.be/fiwpnQyFUa4  (using an acer aspire of 2012 with dual core 1.8GHz and integrate GPU)
* Try It: https://simcecca.github.io/Techniques-for-Drawing-Large-Graphs-Based-on-Connectivity/BCTreeDraw/index.html
* Read about it: 
   * http://simonececcarelli.altervista.org/TesiMagistrale/SimoneCeccarelliTesiMagistrale.pdf  (Italian)
   * Thesis presentation: http://simonececcarelli.altervista.org/TesiMagistrale/presentazioneSimoneCeccarelli.pptx (Italian)
   * continue to read (English)

## Big Graph Drawing
The visualization of conceptually complex data structures is one of the main objectives for many applications.
The advent of big data has produced large and complex networks, which means that traditional visualization systems make them too sophisticated to be included in the final detail.
Visualization must allow the end user to perceive all the hidden structures in the network, overcoming the limits of human perception and allowing the analysis of complex structures.

## The connectivity is important
To obtain an effective visualization, the purpose was to identify techniques for the visualization of large graphs based on connectivity. Connectivity is one of the most important features of a graph because:
* The most important nodes in a graph are those that make it connected, by the fact that they maintain all the contact information between multiple connected zones and represent all their communication.
* Connectivity gives information on the level of reachability in the network
* It is relevant in the theory of graphs and visualization algorithms, since very often it is possible to take a generic problem concerning any graph, and reduce it to its bi- & tri-connected components.
* The structure of a graph's connectivity is planar and gives a high level abstraction of the various components.

## Analysis and Visualization Techniques
Two new types of techniques have been implemented:
* Study of the distribution of the components of a graph through the use of doubly logarithmic scales: allows to analyze the graph in statistics / mathematics terms by distributing its components according to their size in terms of arcs. In particular, it should be noted the use of the logarithmic scale for the analysis since the data of the graphs of these dimensions belong to different orders of magnitude and with a linear scale we would not see anything.
![log-log](http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/images/notredambicomp.png)
* Representation of the structure realized through the conjunction of the bi- & tri-connected components of the graph: 
two new visualization metaphors have been devised. 
1. The graph can also be analyzed by means of a space filling representation, in which intuitiveness is acquired and the parent-child relationship of the various blocks of the structure deriving from the bi- & tri-connected components of the graph under this metaphor is taken into account.
![treemap](http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/images/notredamimplicitt.png)
2. New visualization metaphor for large graphs based on connectivity, which makes use of visualization requirements, studied and conceived specifically in this project to solve this problem.
    * the use of appropriate channels for human perception (such as the connection and color channel) to ensure that attention is immediately paid to certain characteristics of the graph
    * maintain distinct design levels: distinct concepts on distinct levels, thus creating a layered design
    * It is then important to choose the root appropriately so that the best possible area can be used
    * strategies to make information appreciable with different orders of magnitude, such as the size of the various nodes and the subdivision of the space to the various sets of nodes
    * As far as the area is concerned, space must be exploited by personalizing it, without losing the concept of level, thus going to be inspired by a logarithmic spiral
    * One of the most important aspects is the intelligent reduction of the nodes, leaving their implicit semantics in the graph
    * Interaction with the graph, being able to zoom and drag.

![spirale](http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/images/internet.png)
## Table of some elaborated graphs
![table](http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/images/tabellagrafi.png)
![tecnologies](http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/images/tecnologie.PNG)
# Latest Implementations and Research Activities
## Edges between cut-vertex and bi-connected blocks
Starting from a cut-vertex it can have many edges inside the bi-connected blocks to which it belongs, in particular these edges are of two types:
* edges that have other cut-vertexes as endpoints 
* edges that have as endpoints vertex inside one of the bi-connected blocks neighbors to the startpoint

These edges in question have a very different dimensionality, for this reason they are appropriately integrated through logarithmic representations and interactions with the graph.

The edges of these first type are represented by an interactio over the cut-verteces using the **Bezier Curves**.
The other edges are represented with cones that have a width and a color that vary with their number with a logarithmic formula.

## Appropriate Rappresentation of the Bi-connected Components
An important problem is that of the representation of the bi-connected blocks, as they can have big dimensions.
The drawings in thi project use a policy for which:
* if a bi-connected components is relatively small then it will be displayed completely
* otherwise a new type of proxy graph will be used, which will display the nodes with the largest degree in the graph

![newGraphs](http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/images/newGraphs.png)
