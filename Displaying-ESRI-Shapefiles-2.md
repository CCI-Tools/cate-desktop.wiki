## Performance Issue

We currently use the `read_geo_data_collection` op which returns a Fiona collection, because it is the fastest way to load large ESRI Shapefiles and submit them to the 3D globe of Cate Desktop as GeoJSON. Only if we convert complex polygons of large Shapefiles into (center) points, we can achieve a reasonable loading and display performance.

* How can we decide when to convert to points and when is it ok to stay with original geometries?

If we zoom in, it would be nice if we could reload actual polygons and display them. Another option is to click a point to expand it into its associated polygon.

## Other issues

* How to best implement a filter, e.g. `filter_geo_data_collection`, that will return a new Fiona collection. Fiona does not seem to support creating new in-memory collections.
* Each collection must have its own layer and style. How to style the geometries for the display? 
* Features of a collection must be selectable, so that we can use their geometry as input to other operations --> Features may be harmonized with our current implementation of *Placemarks* and the current *Countries* layer.

The GeoJSON DataSource is currently downloaded for a selected variable:

    export function getGeoJSONUrl(baseUrl: string, baseDir: string, layer: VariableVectorLayerState): string {
        return baseUrl + `ws/res/geojson/${encodeURIComponent(baseDir)}/${encodeURIComponent(layer.resName)}?`
            + `level=8`
            + `&var=${encodeURIComponent(layer.varName)}`
            + `&index=${encodeURIComponent((layer.varIndex || []).join())}`
            + `&cmap=${encodeURIComponent(layer.colorMapName)}`
            + `&min=${encodeURIComponent(layer.displayMin + '')}`
            + `&max=${encodeURIComponent(layer.displayMax + '')}`;
    }

This means, if we change the selected variable, Cate Desktop will request a new GeoJSON DataSource! This is very inefficient and we should get rid of the variable-dependency. Color coding w.r.t. a selected variable shall be done in Cate Desktop. We also need to share a DataSource across multiple instances of the Cesium 3D globe, otherwise a 2nd globe will create download and keep in-memory a 2nd DataSource.


