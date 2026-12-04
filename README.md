# Metro Route Optimization

A Python-based metro route simulation developed in March 2025 as part of the Global AI Hub & Akbank Introduction to AI with Python Bootcamp.

## Overview

The project models a metro network as a weighted, undirected graph and calculates optimal routes between stations using graph search algorithms.

## Algorithms

- **Breadth-First Search (BFS):** Finds the route with the fewest connections.
- **A* (A-Star):** Finds the fastest route using a zero-heuristic approach, equivalent to Dijkstra's algorithm.

## Technologies

- Python
- Collections (deque, defaultdict)
- Heapq
- Typing
- Object-Oriented Programming (OOP)

## Example Results

| Departure | Destination | Travel Time |
|---|---|---|
| AŞTİ | OSB | 25 min |
| Batıkent | Keçiören | 21 min |
| Keçiören | AŞTİ | 19 min |

## Requirements

Python 3.x. No external dependencies are required.