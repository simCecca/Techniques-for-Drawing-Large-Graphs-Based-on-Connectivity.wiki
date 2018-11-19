#  Techniques for Drawing Large Graphs Based on Connectivity
In this project the visualization of large graphs was studied through an innovative study founded on visualization techniques that are based on the connectivity of the graph.

## Try and read about it:
* Try It: http://simonececcarelli.altervista.org/TechniquesForDrawingLargeGraphsBasedOnConnectivity/index.html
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
# **** under construction ****
## end of the wiki estimated for 20/11