Dijkstra’s Algorithm in C (Shortest Path)

This repository contains a C implementation of Dijkstra’s Algorithm to find the shortest path from a single source vertex to all other vertices in a weighted graph.

📌 Description

Dijkstra’s Algorithm is a popular graph algorithm used to determine the shortest distance from a source node to every other node in a graph with non-negative edge weights.

This implementation:

Uses an adjacency matrix

Works for a fixed number of vertices

Finds the shortest distances from a given source vertex

🧠 How the Algorithm Works

Initialize all distances as infinity (INT_MAX) except the source.

Repeatedly select the unvisited vertex with the minimum distance.

Mark the selected vertex as visited.

Update the distance of adjacent vertices if a shorter path is found.

Repeat until all vertices are processed.

🛠️ Features

Implementation of Dijkstra’s Algorithm in C

Uses adjacency matrix representation

Handles weighted graphs

Simple and easy-to-understand logic
