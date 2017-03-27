This page describes the execution of the shortest paths computation, its API and several implications. It shall be read after the accompanying [Shortest path computation description](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Shortest-path-computation-description). For sample results, see the [Example](https://github.com/VasiliBaranov/PorousMediaAnalysis/blob/master/Docs/Example/) folder (the [Expected results from -spd](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Example/Expected%20results%20from%20-spd) subfolder represents the shortest paths computation). Scripts to interpret the resulting tiffs can be found in [the corresponding folder](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Matlab%20scripts%20for%20tiff%20reinterpreting).

Table of contents:

1. [API](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Shortest-path-computation-execution#1-api)
2. [Output file formats](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Shortest-path-computation-execution#2-output-file-formats)

# 1. API

The PorousMediaAnalysis program shall be run with the “-spd” option.

The algorithm mostly runs in a single thread. The configuration file format is the same as for the segmentation processing (see the [pore-throat analysis execution](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-execution)).

The algorithm runs over the resampled monolith (so that the pixels of the monolith are cubic). If resampling has not been done, it does it at first. For resampling details, as well as for the input file formats (see the [pore-throat analysis execution](https://github.com/VasiliBaranov/PorousMediaAnalysis/wiki/Pore-throat-analysis-execution)).

At the output, the following files and folders are generated

Console parameter  | Created folders  | Created files
------------- | ------------- | -------------
-spd  | Original, if resampling occurs; CavityIds; ShortestPathDistances  | cavityDescriptions.txt

# 2. Output file formats

At the end of the execution, the _ShortestPathDistances_ and _CavityIds_ folders will be created. Both contain images with the same names as in the Images folder (so that the images in the new folders and the Images folder have one-to-one correspondence).

Each pixel in the _CavityIds_ folder contains the integer value of cavity id to which the pixel belongs. These numbers are interpreted as CMYK values in the images (see the previous “Algorithm” report on Segmentation algorithm). The cavity is determined during the propagation of the shortest distance algorithm until no more pixels are accessible for a given starting pixel. The very first cavity has id 127, ids are incremented by 127 (to make them distinguishable visually). Solid pixels have id 0. There may be void pixels that that do not belong to any cavity because the program exited after it found a cavity that touches all the boundary walls before processing all the cavities. Such unprocessed void pixels have id “the maximum unsigned int number” (std::numeric_limits<unsigned int>::max() in C++ or intmax(‘uint32’) in MATLAB).

Each pixel in the _ShortestPathDistances_ folder contains single-precision values of the shortest distances to the initial pixel in the cavity of the current pixel. These values are also interpreted as CMYK. Solid pixels contain distance -1. Unprocessed void pixels contain the maximum single precision value (std::numeric_limits<float>::max() in C++ or realmax(‘single’) in MATLAB). Scripts to interpret the resulting CMYK-encoded _ShortestPathDistances_ tiffs can be found in [the corresponding folder](https://github.com/VasiliBaranov/PorousMediaAnalysis/tree/master/Docs/Matlab%20scripts%20for%20tiff%20reinterpreting).

One more file, _cavityDescriptions.txt_, is created at the end of the execution. It is a simple text (csv) file. It describes the cavities that were found during the execution. Each line corresponds to a single cavity and the first line specifies the format of lines. The file contains the following columns (see the first line of the file): “CavityId SeedX SeedY SeedZ DistanceToCenter VoidPixelsCount ReachedWallsCount IsReachingAllWalls”. Here,

1. **CavityId**—cavity id, as found in pixels of tiff images in the _CavityIds_ folder
2. **SeedX SeedY SeedZ**—the center of the cavity, from which pore propagation started (the seed pixel)
3. **DistanceToCenter**—Euclidean distance from the seed pixel to the center of the monolith
4. **VoidPixelsCount**—the number of (void) pixels in the cavity (the volume of the cavity)
5. **ReachedWallsCount**—how many monolith walls were reached during propagation in the cavity
6. **IsReachingAllWalls**—a value of zero or one indicating if we reached all the walls in the monolith. This value can trivially be recovered from ReachedWallsCount. For most of the monoliths, ReachedWallsCount shall be six to make IsReachingAllWalls be one. But if a monolith consists of only one slice in any dimension, ReachedWallsCount shall be five. 
