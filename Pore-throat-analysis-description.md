This page describes the final version of the pore-throat analysis on a conceptual level.

# Pore-throat detection algorithm

## Steps overview

1. Do Euclidean distance transform (EDT)
2. Find containing balls, containing ball radii for each pixel
3. Do pore propagation through containing ball radii, track pore seeds (i.e., starting pixels, propagation from which will cover the entire pore)
4. Do watershed propagation through containing ball radii, using these pore seeds as water sources

## Euclidean distance transform
Euclidean distance transform finds the distance to the closest solid pixel for each void pixel (i.e., the largest inscribed sphere).

The algorithm works as described in the very beginning (only introduction) of the paper (Meijster et al. 2000). It can be made even faster, if the entire algorithm is implemented, but the program will be hardly understandable. 

As of 2014, there were the following good reviews of EDT algorithms: (Fabbri et al. 2008) and (Broek & Schouten 2011). 

In the review of 2008, conclusion is the most valuable. It shows that the fastest are the algorithms of (Meijster et al. 2000) and (Maurer, C.R. et al. 2003). They are very similar in performance, but it seems that the algorithm of Maurer et. al. is much more complicated than that of Meijster et. al.

In the review of 2011, the most important are Table 3 and Figure 4. The FEED algorithm shall be excluded, as it is the one of the authors and it is not actually generic. The data show that the fastest exact EDT algorithms are the one of Maurer (and, automatically, Meijster) and a new algorithm, LLT (Lucet 2009). The last one is slightly faster, it uses the Legendre transform, but it seems to be easier for implementation than the one of Meijster.

## Finding containing sphere radii

Each pixel can be associated with a ball that is centered in this pixel and has a radius equal to the EDT value in this pixel. I.e., this ball will touch the nearest solid surface from this pixel.

It is possible to assign to each void pixel the radius of the largest ball that covers this pixel. By doing so, we select the subset of balls that cover all the void pixels of the image. If a ball if fully contained by another larger ball, it will automatically be excluded, because all of the pixels of this contained ball will be assigned to the larger ball. Thus, we refer to the left balls as “containing”. Moreover, if a ball is fully covered by a union of two or more larger balls, it will also be excluded. Thus, containing balls form the minimum subset of balls that cover all the void pixels.

Maximum balls, as defined in (Dong & Blunt 2009), are those balls for which there is not a single larger ball that covers a given maximum ball completely. Thus, containing balls form a subset of maximum balls. But they form a smaller and uniquely defined subset, because they also exclude those balls that are covered by a union of two or more larger balls.

Thus, after assigning pixels to containing balls, each void pixel will possess a “containing ball radius” (CBR) that describes the vicinity of the pixel in a certain way, as it is the radius of the largest ball that contains this pixel. It is possible to view the three-dimensional field of CBR as a coarse-graining of the Euclidean distance field.

Assignment of containing balls to pixels is not unique if a pixel is covered by two containing balls of the same radius. But it the containing ball radii are unique. We will use containing ball centers to start pore propagation, but it is possible to show that all the discussion below does not depend on which ball is marked as containing for a given pixel.

After all the containing balls have been assigned, it is possible to detect and mark those pixels that serve as centers of containing balls.

## Initial pore propagation

After the CBR field is specified for all the pixels, it is possible to determine pores through pixel-by-pixel propagation. The algorithm looks like this:

1. Analyze containing balls in the order of decreasing radii
  1. If the pixel at the center of the ball is still unset, set it to a new pore (otherwise propagation from a previous, larger pore has already covered this pixel and all the pixels that would have been achieved from it)
  1. Assign pore pixels recursively
    * Find all neighboring pixels (according to a D3Q27 lattice), select void pixels with CBR <= the CBR of the current pixel
    * If the encountered pixel is empty, set it to the current pore, repeat the procedure recursively
    * If the encountered pixel already belongs to another pore, mark it as shared, belonging to the two pores, repeat the procedure recursively
    * If the encountered pixel is shared and does not contain the given pore, update the shared ball type to include the current pore, repeat the procedure recursively
    * If the encountered pixel belongs to the current pore, stop recursion
    * If the encountered pixel is shared and the shared pixel type contains the current pore, stop recursion

This procedure is essentially equivalent to depth-first propagation along the pixels. This propagation can be replaced with a breadth-first search. It allows processing large images cell-by-cell.

Only those containing balls will start pores, which lie on locally maximum plateaus of the CBR field (no other pore will be able to reach pixels on such a plateau during propagation). If there are several containing balls on a plateau, only one of them will start a pore, other containing balls on this plateau will be covered by this pore before they will have been processed.
 
We will call those containing balls that start pores as pore seeds. We will use these pore seeds in the next section to propagate pores with the watershed algorithm.

If the exact configuration of these pores is not needed, the algorithm can simply be replaced with finding locally maximum plateaus in the CBR landscape to determine pore seeds.

### Illustration of pore propagation

Let’s imagine that pixels in the image have the following containing ball radii:

![PorePropagationInit](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PorePropagationInit.png)

There are two pores in this image: pore A to the left and pore B to the right. Pore A propagates earlier than pore B. After the propagation from pore A, the following pixels are assigned with the id of pore A (color represents pore A):

![PorePropagationInit](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PorePropagationLeft.png)

After propagation from pore B, some pixels are marked as shared (grey), some belong purely to pore B (blue):

![PorePropagationInit](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Wiki/Images/PorePropagationRight.png)

