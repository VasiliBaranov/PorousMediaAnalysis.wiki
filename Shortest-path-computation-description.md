This section gives the shortest path computation on a conceptual level. It is accompanied by a separate document ([Shortest path computation execution](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Shortest-path-computation-execution)) with program execution description (console parameters, created files or folders, etc). For sample results, see the [Example](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Example/) folder (the [Expected results from -spd](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Example/Expected%20results%20from%20-spd) subfolder represents the shortest paths computation). Scripts to interpret the resulting tiffs can be found in [the corresponding folder](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Matlab%20scripts%20for%20tiff%20reinterpreting).

Table of contents:

1. [Algorithm](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Shortest-path-computation-description#1-algorithm)
2. [Selection of the starting pixel](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Shortest-path-computation-description#2-selection-of-the-starting-pixel)

# 1. Algorithm

I calculate the [shortest distances](http://en.wikipedia.org/wiki/Shortest_path_problem) for each void pixel in the monolith (except for pixels some unreachable cavities) from a certain single starting pixel. The result looks like this (white—solid):

![Shortest paths](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/ShortestPaths.png)

This is the reproduction of [Fig. 8](http://pubs.rsc.org/en/content/articlehtml/2016/nj/c5nj02814k#imgfig8) from [Hormann et al., 2015](http://pubs.rsc.org/en/content/articlelanding/2016/nj/c5nj02814k).

The program operates as follows:

1. The starting pixel is selected. It is a void pixel closest to the center of the monolith
2. The monolith is represented as a graph. Each void pixel is a node of the graph. Pixels are connected to 26 neighboring void pixels. Distances to neighbors (weights on the graph edges) are real Euclidean distances between pixels
3. [Dijkstra’s shortest path algorithm](http://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) is run over the monolith to determine shortest paths to every accessible void pixel. We terminate the run of the Dijkstra’s algorithm when there are no more void pixels accessible from the current initial pixel (though there may be inaccessible void pixels)
4. If we could not reach all the six walls of the monolith, we select the next unprocessed void pixel as close to the center as possible and run the Dijkstra’s algorithm again, until we find a starting pixel that is in the cavity that contacts all the six monolith walls
5. If there are no unprocessed void pixels and we have not reached all the six monolith walls  in a single propagation, the algorithm terminates

This algorithm may leave some cavities unprocessed. This happens when we encounter a cavity that reaches all the walls and terminate the program before processing all the cavities. This logic can easily be changed in the code (to processing all the cavities, until no void pixels are left), but i did not do it to make processing slightly faster.

# 2. Selection of the starting pixel

1. We determine the center pixel of the monolith
2. If this pixel is void, we start the shortest path algorithm from this pixel
3. Otherwise, we expand step-by-step a cubic box with the center at this pixel. At each step, we 
  1. increase the size of the box by 1 pixel
  1. iterate over pixels at the boundary of the box until we meet a void pixel
4. We use this pixel as a starting one

Actually, this method may miss void pixels closest to the center of the monolith, because we do not search pixels in spherical shells. But expanding a cubic box instead of a spherical shell is much faster and for our task is sufficiently precise.

If the shortest path propagation could not reach all the six boundary walls and void pixels remain in the monolith, we need to select the next starting pixel. We do this by the same algorithm. We start box expansion from the box size value from the previous expansion. We also do not use already processed pixels as starting pixels for new cavities.
