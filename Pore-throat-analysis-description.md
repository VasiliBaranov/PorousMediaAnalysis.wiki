This page describes the pore-throat analysis on a conceptual level. Program execution (console parameters, config file, created files and folders) can be found in an accompanying document [Pore-throat analysis execution](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-execution). For "real" sample results, see the [Example](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Example/) folder (the [Expected results from -all](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Example/Expected%20results%20from%20-all) subfolder represents the pore-throat analysis). Scripts to interpret the resulting tiffs can be found in [the corresponding folder](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Matlab%20scripts%20for%20tiff%20reinterpreting).

Table of contents:

1. [Pore-throat detection algorithm](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#1-pore-throat-detection-algorithm)
  1. [Steps overview](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#11-steps-overview)
  1. [Euclidean distance transform](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#12-euclidean-distance-transform)
  1. [Finding containing sphere radii](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#13-finding-containing-sphere-radii)
  1. [Initial pore propagation](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#14-initial-pore-propagation)
  1. [Watershed through containing ball radii](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#15-watershed-through-containing-ball-radii)
2. [Examples](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#2-examples)
  1. [Color coding](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#21-color-coding)
  1. [Polymer monolith](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#22-polymer-monolith)
  1. [Silica monolith](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#23-silica-monolith)

# 1. Pore-throat detection algorithm

## 1.1. Steps overview

1. Do Euclidean distance transform (EDT)
2. Find containing balls, containing ball radii for each pixel
3. Do pore propagation through containing ball radii, track pore seeds (i.e., starting pixels, propagation from which will cover the entire pore)
4. Do watershed propagation through containing ball radii, using these pore seeds as water sources

These steps correspond to panels B-E in the following image:
![Complete execution](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/CompleteExecution.png)
Panel A encodes the original geometry (black—void, white—solid).
This image is equivalent to [Fig. 3](http://pubs.rsc.org/en/content/articlehtml/2016/nj/c5nj02814k#imgfig3) in [Hormann et al., 2015](http://pubs.rsc.org/en/content/articlelanding/2016/nj/c5nj02814k).

Radii of "containing balls" from step 3 are often called [local thickness](https://imagej.net/Local_Thickness). Euclidean Distance Transform, local thickness, and some variants of watershed segmentation can be done in [ImageJ](https://imagej.nih.gov/ij/) as well. But ImageJ is slow and can not handle (at all or at least efficiently) relatively large geometries.

## 1.2. Euclidean distance transform
Euclidean distance transform finds the distance to the closest solid pixel for each void pixel (i.e., the largest inscribed sphere).

The algorithm works as described in the very beginning (only introduction) of the paper ([Meijster et al. 2000](http://link.springer.com/chapter/10.1007/0-306-47025-X_36)). It can be made even faster, if the entire algorithm is implemented, but the program will be hardly understandable. 

As of 2014, there were the following good reviews of EDT algorithms: ([Fabbri et al. 2008](http://doi.acm.org/10.1145/1322432.1322434)) and ([Broek & Schouten 2011](http://repository.ubn.ru.nl/handle/2066/91729)).

In the review of 2008, conclusion is the most valuable. It shows that the fastest are the algorithms of ([Meijster et al. 2000](http://link.springer.com/chapter/10.1007/0-306-47025-X_36)) and ([Maurer, C.R. et al. 2003](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=1177156&abstractAccess=no&userType=inst)). They are very similar in performance, but it seems that the algorithm of Maurer et. al. is much more complicated than that of Meijster et. al.

In the review of 2011, the most important are Table 3 and Figure 4. The FEED algorithm shall be excluded, as it is the one of the authors and it is not actually generic. The data show that the fastest exact EDT algorithms are the one of Maurer (and, automatically, Meijster) and a new algorithm, LLT ([Lucet 2009](http://www.sciencedirect.com/science/article/pii/S0262885606003647)). The last one is slightly faster, it uses the Legendre transform, but it seems to be easier for implementation than the one of Meijster.

## 1.3. Finding containing sphere radii

Each pixel can be associated with a ball that is centered in this pixel and has a radius equal to the EDT value in this pixel. I.e., this ball will touch the nearest solid surface from this pixel.

It is possible to assign to each void pixel the radius of the largest ball that covers this pixel. By doing so, we select the subset of balls that cover all the void pixels of the image. If a ball if fully contained by another larger ball, it will automatically be excluded, because all of the pixels of this contained ball will be assigned to the larger ball. Thus, we refer to the left balls as “containing”. Moreover, if a ball is fully covered by a union of two or more larger balls, it will also be excluded. Thus, containing balls form the minimum subset of balls that cover all the void pixels.

Maximum balls, as defined in ([Dong & Blunt 2009](http://link.aps.org/doi/10.1103/PhysRevE.80.036307)), are those balls for which there is not a single larger ball that covers a given maximum ball completely. Thus, containing balls form a subset of maximum balls. But they form a smaller and uniquely defined subset, because they also exclude those balls that are covered by a union of two or more larger balls.

Thus, after assigning pixels to containing balls, each void pixel will possess a “containing ball radius” (CBR) that describes the vicinity of the pixel in a certain way, as it is the radius of the largest ball that contains this pixel. It is possible to view the three-dimensional field of CBR as a coarse-graining of the Euclidean distance field.

Assignment of containing balls to pixels is not unique if a pixel is covered by two containing balls of the same radius. But it the containing ball radii are unique. We will use containing ball centers to start pore propagation, but it is possible to show that all the discussion below does not depend on which ball is marked as containing for a given pixel.

After all the containing balls have been assigned, it is possible to detect and mark those pixels that serve as centers of containing balls.

## 1.4. Initial pore propagation

### 1.4.1. Pore propagation idea

After the CBR field is specified for all the pixels, it is possible to determine pores through pixel-by-pixel propagation. The algorithm looks like this:

1. Analyze containing balls in the order of decreasing radii
  1. If the pixel at the center of the ball is still unset, set it to a new pore (otherwise propagation from a previous, larger pore has already covered this pixel and all the pixels that would have been achieved from it)
  1. Assign pore pixels recursively
    * Find all neighboring pixels (according to a [D3Q27](http://www.frontiersin.org/files/Articles/81408/fphy-02-00022-HTML/image_m/fphy-02-00022-g001.jpg) [lattice](http://en.wikipedia.org/wiki/Lattice_Boltzmann_methods#Lattices_and_the_DnQm_classification)), select void pixels with CBR <= the CBR of the current pixel
    * If the encountered pixel is empty, set it to the current pore, repeat the procedure recursively
    * If the encountered pixel already belongs to another pore, mark it as shared, belonging to the two pores, repeat the procedure recursively
    * If the encountered pixel is shared and does not contain the given pore, update the shared ball type to include the current pore, repeat the procedure recursively
    * If the encountered pixel belongs to the current pore, stop recursion
    * If the encountered pixel is shared and the shared pixel type contains the current pore, stop recursion

This procedure is essentially equivalent to [depth-first propagation](http://en.wikipedia.org/wiki/Depth-first_search) along the pixels. This propagation can be replaced with a [breadth-first search](http://en.wikipedia.org/wiki/Breadth-first_search). It allows processing large images cell-by-cell.

Only those containing balls will start pores, which lie on locally maximum plateaus of the CBR field (no other pore will be able to reach pixels on such a plateau during propagation). If there are several containing balls on a plateau, only one of them will start a pore, other containing balls on this plateau will be covered by this pore before they will have been processed.
 
We will call those containing balls that start pores as pore seeds. We will use these pore seeds in the next section to propagate pores with the watershed algorithm. 

Please note that the brief description on the [home page](https://github.com/VasiliBaranov/PorousMediaAnalysis) contains a separate step of finding pore seeds, prior to the initial pore propagation and watershed segmentation. It is done for simplicity; in actual execution, pore seeds are determined during the initial pore propagation.

If the exact configuration of these pores is not needed, the algorithm can simply be replaced with finding locally maximum plateaus in the CBR landscape to determine pore seeds.

### 1.4.2. Illustration of pore propagation

Let’s imagine that pixels in the image have the following containing ball radii:

![PorePropagationInit](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PorePropagation/Init.png)

There are two pores in this image: pore A to the left and pore B to the right. Pore A propagates earlier than pore B. After the propagation from pore A, the following pixels are assigned with the id of pore A (color represents pore A):

![PorePropagationInit](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PorePropagation/Left.png)

After propagation from pore B, some pixels are marked as shared (grey), some belong purely to pore B (blue):

![PorePropagationInit](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PorePropagation/Right.png)
FIG 1. Illustration of propagation through containing ball radii (CBR)

### 1.4.2. Illustration of EDT, Containing ball/sphere radii (local thickness), and initial pore propagation

![SchematicEdt_LocalThickness_InitPropagation](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/Watershed/SchematicEdt_LocalThickness_InitPropagation.png)

Red and blue lines represent different pores. The relief in Panel C is slightly shifted below. Panels A-C here correspond to the panels B-D in the image from Steps overview.

## 1.5. Watershed through containing ball radii

### 1.5.1. Watershed idea

In 3D, the areas of shared pixels are much larger and sometimes even consume more space than pores, which is of course not desired. Moreover, it makes coordination numbers unrealistic (pores spread largely and have a lot of connections with other pores). One of the possible solutions to the problem of too large coordination numbers is to modify the algorithm to produce somehow single-pixel shared boundaries. A natural solution is to implement a [watershed segmentation algorithm](http://en.wikipedia.org/wiki/Watershed_%28image_processing%29).

There are several variants of the watershed algorithm. One of them corresponds to searching for the basins of attraction (through steepest descent) for attractors in a relief which is coded by values in each pixel (in our case, in a CBR field, taken with a negative sign). This procedure will produce results very similar to the ones from the previous section. Indeed, let’s look again at [FIG 1](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#142-illustration-of-pore-propagation). Here, orange cells belong only to pore A (according to algorithm from the previous), blue cells belong only to pore B, grey cells are shared.

![Watershed incorrect](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/Watershed/Incorrect.png)

Steepest descent from pixels with red border leads only to orange pixels. Steepest descent from pixels with green border leads only to blue pixels. But steepest descent from grey pixels with black boundaries will lead both to the left and to the right, thus, they will remain shared. In general, steepest descent decreases areas of shared plateaus by one pixel at boundaries of shared plateaus.

In the literature on the watershed algorithm, it is common to assign each pixel to only one basin of attraction (one pore), which in our case is inappropriate.

Another variant of the watershed segmentation is in “placing a water source in each regional minimum, to flood the relief from sources, and build barriers when different sources are meeting. The resulting set of barriers constitutes a watershed by flooding.” We will maintain an additional parameter, “current water level”. On each iteration, we propagate only to those void unset neighboring pixels whose level is equal to the current water level. We do not increase the current “water level” until all the achievable pixels on this water level are covered with water. I will the term “local iteration number” to indicate the number of iterations to reach a given pixel after the water level has been increased for the last time. Pixels on plateaus have large local iteration numbers.

If the relief contains large plateaus, this algorithm will produce watershed lines somewhere in the middle of each plateau, which is exactly what we need. These shared pixels will have equal local iteration numbers. The relief that is used in this algorithm is the same relief for the steepest descent, i.e., CBR with negative sign. We will call the containing ball radius as “depth” of the relief.

Let’s say we have the system with the following “depths” of the relief (each cell is one pixel):

![Watershed init](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/Watershed/Init.png)

Let’s assume there is pore A to the left of the image and pore B to the right of the image. If we do correct watershed propagation, we propagate through the central row at first from both pores. Both pores meet at the central cell. The next table depicts local iterations for both pores for water depth = 10 (color represents pore id, the grey cell is shared between two pores, empty cells are those pixels that have not been yet processed).

![Watershed first step](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/Watershed/FirstStep.png)

Then we increase water level to reach depth = 5, and all the pixels which are neighbors of the filled pixels become filled as well.

![Watershed second step](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/Watershed/SecondStep.png)

### 1.5.2. Watershed illustration

![SchematicWatershed](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/Watershed/SchematicWatershed.png)

Black lines represent the relief (in our case, of "minus CBR"/"minus local thickness"). Circles of different color represent voxels belonging to different pores. Solid circles are watershed boundary voxels at a given iteration, empty circles are internal pore voxels.

### 1.5.3. Watershed implementation

To do watershed, we need some initial water sources positions. These positions are taken as pore seeds determined during the [initial pore propagation](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-description#14-initial-pore-propagation).

If the entire system can be loaded into computer memory, the watershed algorithm looks like follows.
We will use a special “hierarchical queue”, a typical data structure used in the watershed implementations.([Bieniek & Moga 2000](http://www.sciencedirect.com/science/article/pii/S0031320399001545); [Meyer 1994](http://www.sciencedirect.com/science/article/pii/0165168494900604); [Meyer & Beucher 1990](http://www.sciencedirect.com/science/article/pii/104732039090014M)). It is a vector of [queues](http://en.wikipedia.org/wiki/Queue_%28abstract_data_type%29) of pixels to visit. Each queue contains pixels with the same depth (i.e., the containing ball radius). The index of the vector represents the depth of the pixels in the queue. The length of the queue is the maximum containing ball radius (or the maximum Euclidean distance) encountered in the monolith (it is known from previous steps). We could increase it by one (one additional element for zero distance), but pixels with zero distance are never processed, as they are solids.

We initialize this queue by putting known initial water source positions in queues with corresponding depths.

Then,

1. for each depth, starting from maximum depth, we do simultaneous propagation for all the pores simultaneously. I.e.,
  1. while the current queue is not empty, pop the next element (the current node) from it
    * update the neighbors of the current node and add them to queues, if necessary

Updating and adding neighbors looks as follows:

1.	for all the neighboring void pixels, whose containing ball radius (CBR) is not larger than the CBR of the current pixel
  1. if the neighbor is marked with the current pore, do nothing
  1. if the neighbor is marked as shared and contains the current pore, do nothing
  1. if the neighbor is not marked yet, mark it as the current pore, push it to the queue with the depth of a neighbor (propagation will continue from this pixel)
  1. if the neighbor is marked with another pore, mark it as shared (between the two pores), do not update queues (propagation stops at this pixel)
  1. if the neighbor is marked as shared, but does not contain the current pore, update the shared ball type to include the current pore, do not update queues

This algorithm works as a series of [breadth-first searches](http://en.wikipedia.org/wiki/Breadth-first_search) (due to the queue data structure), but each breadth-first search is restricted to pixels with the given CBR. We can only add starting pixels for breadth-first searches with lower depth (CBR).

This implementation does not use explicit local iterations (the ones explained above), because breadth-first searches maintain them implicitly. So two-breadth first searches from different pore seeds (water sources) will meet at centers of plateaus between them.

# 2. Examples

For "real" sample results, see the [Example](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Example/) folder (the [Expected results from -all](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Example/Expected%20results%20from%20-all) subfolder represents the pore-throat analysis).

## 2.1. Color coding

EDT and CBR square values are stored directly in images. Image metadata only specify that these values shall be interpreted as CMYK colors. It allows inspecting the results visually and avoids any additional visualization overhead.

EDT and CBR values are stored as unsigned integers (four bytes per pixel). CMYK color coding also requires exactly four bytes per pixel. Each byte represents a corresponding color: the first byte is cyan, the second one is magenta, the third one is yellow, and the last one is black. CMYK is subtractive scheme. I.e., zero value in a byte corresponds to a white pixel. The larger is the value, the more you “subtract” from the white color. So the value 255 in the byte for magenta is the strongest magenta. The value 255 in the entire integer (the byte for cyan is covered with ones, all other bytes are zero) corresponds to the pure cyan. Scripts for interpreting CMYK-encoded tiffs can be found in [the corresponding folder](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Matlab%20scripts%20for%20tiff%20reinterpreting).

This scheme leads to a certain peculiarity: the value 256 is represented as 1 in the byte for magenta + 1 in the byte for cyan (256 = 255 * 1 + 1), which means that neither magenta nor cyan are pronounced, and the pixel is almost white. It explains white “isosurface” lines in figures for EDT below and almost white containing ball radii in below.

To make pore ids and shared pixel ids distinguishable, pore ids start from 127 (strong cyan) and are increased. When pore id reaches 255, the next one is 256 + 127 (strong cyan and strong magenta). It makes all the pores visible. Shared pixel type ids are started from the maximum value of unsigned integers and are decreased. It corresponds to black colors. Thus, pores and shared pixels are well distinguishable from each other and from white solid pixels.

## 2.2. Polymer monolith

In this section, we describe the application of the program to the reconstructed sample—polymer monolith—which is described and analyzed in [this paper](http://www.sciencedirect.com/science/article/pii/S1369702114002533). At first, we will describe the application of the program to a single 2D slice of the monolith, because it is very visual. Then, we will describe the application of the program to the entire 3D reconstruction of this monolith.

### 2.2.1. Single 2D image

Application of this algorithm to a single 2D slice of a polymer monolith.

***

A. Initial monolith. White is solid, black is void.

![Polymer monolith 2D. Reconstruction](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith2D/Init.png)

***

B. Euclidean distance transform (square values). These values are interpreted as CMYK colors. Pure white is in solid pixels.

![Polymer monolith 2D. Euclidean distance transform](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith2D/EuclideanDistanceTransform.png)

***

C. Containing ball radii (square values). These values are interpreted as CMYK colors. Pure white is in solid pixels.

![Polymer  monolith 2D. Containing ball radii](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith2D/ContainingBallRadii.png)

***

D. Pore ids and shared pixel types ids. These values are interpreted as CMYK colors. White refers to solid pixels. Cyan refers to pores, black refers to shared pixels.

![Polymer  monolith 2D. Pore ids and shared pixel types ids](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith2D/PoresThroatsInit.png)

***

E. Pore ids and shared pixel types ids after watershed segmentation. These values are interpreted as CMYK colors. White refers to solid pixels. Cyan refers to pores, black refers to shared pixels.

![Polymer  monolith 2D. Pore ids and shared pixel types ids after watershed](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith2D/PoresThroatsWatershed.png)

### 2.2.2. 3D reconstruction

Application of this algorithm to the entire polymer monolith (in 3D) is below:

***

A. Initial monolith. White is solid, black is void.

![Polymer monolith 3D. Reconstruction](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith3D/Init.png)

***

B. Euclidean distance transform (square values). These values are interpreted as CMYK colors. Pure white is in solid pixels.

![Polymer monolith 3D. Euclidean distance transform](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith3D/EuclideanDistanceTransform.png)

***

C. Containing ball radii (square values). These values are interpreted as CMYK colors. Pure white is in solid pixels.

![Polymer  monolith 3D. Containing ball radii](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith3D/ContainingBallRadii.png)

***

D. Pore ids and shared pixel types ids. These values are interpreted as CMYK colors. White refers to solid pixels. Cyan refers to pores, black refers to shared pixels.

![Polymer  monolith 3D. Pore ids and shared pixel types ids](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith3D/PoresThroatsInit.png)

***

E. Pore ids and shared pixel types ids after watershed segmentation. These values are interpreted as CMYK colors. White refers to solid pixels. Cyan refers to pores, black refers to shared pixels.

![Polymer  monolith 3D. Pore ids and shared pixel types ids after watershed](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PolymerMonolith3D/PoresThroatsWatershed.png)

## 2.3. Silica monolith

In this section, we describe the application of the program to the reconstructed sample—silica monolith—which is described and analyzed in [these](http://www.sciencedirect.com/science/article/pii/S0021967311017924) [papers](http://www.sciencedirect.com/science/article/pii/S0021967313013721).

We will describe the application to the entire 3D reconstruction of the monolith at once.

***

A. Initial monolith. White is solid, black is void.

![Silica monolith. Reconstruction](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/SilicaMonolith/Init.png)

***

B. Euclidean distance transform (square values). These values are interpreted as CMYK colors. Pure white is in solid pixels.

![Silica monolith. Euclidean distance transform](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/SilicaMonolith/EuclideanDistanceTransform.png)

***

C. Containing ball radii (square values). These values are interpreted as CMYK colors. Pure white is in solid pixels.

![Silica monolith. Containing ball radii](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/SilicaMonolith/ContainingBallRadii.png)

***

D. Pore ids and shared pixel types ids. These values are interpreted as CMYK colors. White refers to solid pixels. Cyan refers to pores, black refers to shared pixels.

![Silica monolith. Pore ids and shared pixel types ids](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/SilicaMonolith/PoresThroatsInit.png)

***

E. Pore ids and shared pixel types ids after watershed segmentation. These values are interpreted as CMYK colors. White refers to solid pixels. Cyan refers to pores, black refers to shared pixels.

![Silica monolith. Pore ids and shared pixel types ids after watershed](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/SilicaMonolith/PoresThroatsWatershed.png)

