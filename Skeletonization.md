**UPDATE: no more needed! :)**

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

***

## An idea by Arcol

Here is my idea:

Do at each vertex a bisector line and connect their midpoints.

### Allowed area: The area of polyline

### Algorithm:
1. Iterate through vertices and draw a bisector line, the length is where it reach the perimeter of the allowed area. 
2. Determine the midpoints of each bisector line
3. Connect the midpoints to its nearest neighboor, if and only if the connecting line travels within the allowed area only. [Here are a python example](http://www.ariel.com.au/a/python-point-int-poly.htm)] and the [original site with many useful 2D math solution](http://paulbourke.net/geometry/linefacet/).
4. Cleanup. Remove segments which are under a threshold. The threshold may be coming from physical experiment of printing (lets say: no segment under 0.1mm) OR the threshold is the shortest segment of the original polyline

To test the idea, I drew several testcases in qcad. Here is a dump of the pictures:

![test1](http://farm8.staticflickr.com/7166/6504304259_a7df02b9f8.jpg)
![test1](http://farm8.staticflickr.com/7004/6504307645_a83b827b7c.jpg)
![test1](http://farm8.staticflickr.com/7028/6504316929_ac33347e9f_z.jpg)
![test1](http://farm8.staticflickr.com/7142/6504321687_770594b9af.jpg)
![test1](http://farm8.staticflickr.com/7170/6504325895_f155f41799.jpg)
![test1](http://farm8.staticflickr.com/7172/6504329663_677762d83f.jpg)

Approximation a curved line (make a polyline first):

![approximation](http://farm8.staticflickr.com/7167/6504348733_da7826c49b.jpg)
![approximation](http://farm8.staticflickr.com/7173/6504353449_65b229ee5a.jpg)

More corner cases:

![Crescent shape](http://farm8.staticflickr.com/7019/6504386861_4583a3f875.jpg)
![Crescent shape](http://farm8.staticflickr.com/7027/6504394087_98c402bd04.jpg)
![Crescent shape](http://farm8.staticflickr.com/7014/6504405613_01b40eb592.jpg)
![Crescent shape](http://farm8.staticflickr.com/7152/6504419565_8f5005517e.jpg)

A really tricky corner case:)

![Watch the corner:)](http://farm8.staticflickr.com/7156/6504445581_0950e9b613.jpg)
![Watch the corner:)](http://farm8.staticflickr.com/7011/6504473073_0a3fe82b73_z.jpg)
![Watch the corner:)](http://farm8.staticflickr.com/7031/6504482069_2760421a3f_z.jpg)

A really steril testcase:

![Steril testcase](http://farm8.staticflickr.com/7034/6504492467_c802b7b734.jpg)
![Steril testcase](http://farm8.staticflickr.com/7160/6504498657_e4a0424ed2.jpg)
