## Performance Issue

We currently use the `read_geo_data_collection` op which returns a Fiona collection, because it is the fastest way to load large ESRI Shapefiles and submit them to the 3D globe of Cate Desktop. Only if we convert complex polygons of large Shapefiles into (center) points, we can achieve a reasonable loading and display performance.

* How can we decide when to convert to points and when is it ok to stay with original geometries?

If we zoom in, it would be nice if we could reload actual polygons and display them. Another option is to click a point to expand it into its associated polygon.

## Other issues

* How to best implement a filter, e.g. `filter_geo_data_collection`, that will return a new Fiona collection.
* How to style the geometries for the display? Each collection must have its own layer and style.
