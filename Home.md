# Azavea Compactness Stats
Azavea has extensive experience calculating and analyzing legislative district compactness. Generally, we have used four common compactness metrics known as Polsby-Popper, Schwartzberg, Area/Convex Hull and Reock. You can find background information on these metrics and why they were chosen in our past [white papers](https://www.azavea.com/reports/redistricting-white-papers/) on the topic.

Azavea calculated these four compactness measures for all 6,779 state legislative districts in the United States. This includes 1,954 State Upper districts and 4,825 SState Lower districts for 50 states, Washington D.C. and Puerto Rico.

## Data Sources
Data on state legislative districts was obtained from the 2014 [U.S. Census Bureau Tiger Line](https://www.census.gov/geo/maps-data/data/tiger-line.html) shapefiles. This includes all up-to-date redistricted (from the 2010 Census) state legislative districts for the entire U.S. In addition to state legislative districts, the Census Bureau Tiger Line shapefiles include shapes that only exist for cartographic purposes, which were eliminated from the analysis.

### Projections
To prepare the data for processing, all contiguous U.S. state legislative districts were re-projected in GIS software to Albers Equal Area Conic. This ensures that when calculating area and perimeter measures, each district has a minimal amount of distortion, so districts in different parts of the country can be accurately compared to one another. However, this projection still results in distortion for Alaska and Hawaii. So, each of those state's districts were re-projected to their respective state Albers Equal Conic projection.

## Compactness Measures

### Polsby-Popper
![Polsby-Popper](https://github.com/cicero-data/compactness-stats/blob/master/img/polsby-popper.png)

The Polsby-Popper measure is a ratio of the area of the district to the area of a circle whose circumference is equal to the perimeter of the district.

The formula for calculating the Polsby-Popper score is:

![](http://www.sciweavers.org/tex2img.php?eq=4%20%5Cpi%20%20%5Ctimes%20%20%5Cfrac%7BA%7D%7B%20P%5E%7B2%7D%20%7D%20&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=0)

where _A_ is the area of the district and _p_ is the perimeter of the district.

### Schwartzberg
![Schwartzberg](https://github.com/cicero-data/compactness-stats/blob/master/img/schwartzberg.png)

The Schwartzberg score is a ratio of the perimeter of the district to the circumference of a circle whose area is equal to the area of the district.

To generate the Schwartzberg score, first the circumference of a circle with an equal area of the district must be calculated. To do so, use the formula:

![Formula to generate circumference of a circle](http://www.sciweavers.org/tex2img.php?eq=r%3D%20%5Csqrt%7BA%2F%20%5Cpi%20%7D%20&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=)

where _A_ is the area of the district and _r_ is the radius. With the radius calculated, use the following formula to generate the circumference (perimeter):

![C=2 \pi r](http://www.sciweavers.org/tex2img.php?eq=C%3D2%20%5Cpi%20r&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=)

Finally, generate the Schwartzberg score using the following ratio:

![1/ \frac{P}{C}](http://www.sciweavers.org/tex2img.php?eq=1%2F%20%5Cfrac%7BP%7D%7BC%7D%20&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=)

where _P_ is the perimeter of the district and _C_ is the circumference (perimeter) of the circle with the same area. In this case, we have taken the inverse of the number so that it falls on a scale of 0 to 100.

### Area/Convex Hull
![Area/Convex Hull](https://github.com/cicero-data/compactness-stats/blob/master/img/area-convex_hull.png)

The Area/Convex Hull score is a ratio of the area of the district to the area of the minimum convex polygon that can enclose the district's geometry.

To generate convex hull polgyons in PostGIS:

    CREATE TABLE convexhull_table AS
    SELECT gid, geoid, ST_ConvexHull(districts_table.geom) AS geom
    FROM districts_table;

With convex hull polygons generated, the ratio can be calculated using the formula:

![\frac{A}{Area of Minimum Convex Polygon} ](http://www.sciweavers.org/tex2img.php?eq=%20%5Cfrac%7BA%7D%7BArea%20of%20Minimum%20Convex%20Polygon%7D%20&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=)

where _A_ is the area of the district.

### Reock
![Reock](https://github.com/cicero-data/compactness-stats/blob/master/img/reock.png)

For Reock calculations, first a minimum bounding circle must be generated for each district. Using PostGIS:

    CREATE TABLE mbc_table AS
    SELECT gid, geoid, ST_MinimumBoundingCircle(districts_table.geom) AS geom
    FROM districts_table;

Once minimum bounding circles are generated, the ratio can be calculated. The Reock score is a measure of the ratio of the district to the area of the minimum bounding circle that encloses the district's geometry.

![\frac{A}{Area of Minimum Bounding Circle}](http://www.sciweavers.org/tex2img.php?eq=%20%5Cfrac%7BA%7D%7BArea%20of%20Minimum%20Bounding%20Circle%7D%20&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=)

where _A_ is the area of the district.

### Footnotes

All scores were multiplied by 100 for readability.