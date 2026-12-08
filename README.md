<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=110&color=0:010208,60:071436,100:3b0764&text=A*%20vs%20Dijkstra&fontColor=dbeafe&fontSize=42&desc=same%20grid%2C%20two%20algorithms%2C%20one%20winner&descAlignY=78&descSize=15" width="100%"/>

<img src="https://img.shields.io/badge/algorithms-graphs-3b82f6?style=for-the-badge&labelColor=02050f"/>
<img src="https://img.shields.io/badge/status-WIP-7c3aed?style=for-the-badge&labelColor=02050f"/>

</div>

A side-by-side demo of **A\*** and **Dijkstra's algorithm** on the same grid, showing how a good heuristic changes the number of nodes explored.

## Plan

- [ ] Grid with walls, a start and a goal (editable)
- [ ] Dijkstra with a binary-heap priority queue
- [ ] A\* with Manhattan, Euclidean and octile heuristics
- [ ] Step-by-step animation of the open and closed sets
- [ ] Stats: nodes expanded, path length, time taken

## Why it's interesting

Dijkstra expands nodes in every direction; A\* adds `h(n)`, an estimate of the remaining distance, so it expands toward the goal first. With an admissible heuristic A\* still finds the optimal path, usually after expanding far fewer nodes.
