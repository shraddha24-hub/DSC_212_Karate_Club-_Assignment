# DSC_212_Karate_Club-_Assignment_by_Shraddha_Pathak_IMS24302
## Implementation of recursive spectral modularity to detect communities in the Wayne W. Zachary's Karate Club network, including visualisations and node-metric analysis.
---
### Name: Shraddha Pathak
### Roll no.: IMS24302
### Batch: BS-MS 2024
### Course: DSC212 Mathematical Foundations to Data Science
### Course Instructor: Dr. Saptarshi Bej
---
## Recursive Spectral Modularity - Karate Club Graph
#### This project applies recursive spectral modularity to identify communities in Zachary's Karate Club network. The method follows Newman's approach, where communities are identified by splitting the graph according to the leading eigenvector of the modularity matrix. The algorithm continues splitting until no further improvement in modularity is possible, or when two consecutive iterations produce the same partition. This prevents unnecessary recursion and provides a natural stopping point.
---
## Overview
#### Spectral modularity is a community detection method that uses the eigenvalues and eigenvectors of the modularity matrix to determine meaningful divisions within a network. In this project:

#### 1.The Karate Club graph is loaded using NetworkX.
#### 2.The modularity matrix is computed for the current community.
#### 3.The graph is split into two groups according to the sign of the leading eigenvector.
#### 4.Each resulting subgraph is tested to see if further splitting improves modularity.
#### 5.The process repeats recursively across communities.
#### 6.The loop ends automatically once two consecutive iterations produce the same partition, indicating convergence.
#### At each iteration, node-level metrics are recorded: Degree centrality, Betweenness centrality, Closeness centrality, Clustering coefficient and evolving structure is visualized. This makes it easy to study how community formation influences node importance over time.
## Installation
#### Installing the required packages:
pip install networkx numpy pandas matplotlib
