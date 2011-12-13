We need an algorithm to transform a thin polygon into a polyline by collapsing its edges. *Thin polygon* here means that it's a polygon whose width doesn't exceed a given known value.

In the following example, the input polygons (defined as XY points) are in black and the desired output is in orange. We do not care about the exact position of the resulting skeleton polyline, so there's large tolerance there.

![Thin polygons](http://i42.tinypic.com/2akazb.png)
![Thin polygons](http://dl.dropbox.com/u/3775100/thin_polygons2.png)

One option is to compute the [straight skeleton](http://en.wikipedia.org/wiki/Straight_skeleton) of the polygon and then remove all the leafs (lines going to vertices). This could be accomplished using one of the following options:

* <strike>make Perl bindings for CGAL</strike> unfortunately, CGAL license is not compatible with GPL
* make a Perl or C or C++ port of the [camp skeleton](http://code.google.com/p/campskeleton/) Java library
* make a new straight skeleton implementation (could this be easier since we're dealing with a subset of polygons?)

Other ideas include:

* [Voronoi diagrams](http://en.wikipedia.org/wiki/Voronoi_diagram) but I didn't get much far there
* find a way to split the polygons in their sides (halves) and only use one (we don't care much that the result isn't in the very middle)

This problem is known as [skeletonization](http://www.google.com/search?q=skeletonization) or [topological skeleton](http://en.wikipedia.org/wiki/Topological_skeleton) or [medial axis](http://en.wikipedia.org/wiki/Medial_axis). It is a common problem for GIS applications (for example, to find the axis of a river). The Internet is full of theoretical papers, but they don't provide any code implementation or they talk about bitmaps.