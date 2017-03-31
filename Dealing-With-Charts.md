Here are some thoughts on how to integrate charts in the Cate Desktop front-end.

## Plotting Mechanisms

1. Users invoke plotting operations offered by the Cate Python API. The outputs of plotting operations could be special resources (image files / image streams) created from `matplotlib` figures. Cate Desktop displays them as non-functional image views. Plot modifications have to be done by modifying the operation step's parameters.
2. Plotting is done in the front-end (JavaScript, e.g. [plotly.js](https://plot.ly/javascript/) and/or [stack.gl](http://stack.gl/)). Data sources for the plots are `DataArray` or `Series` variables. A cate-webapi REST call (similar to OPeNDAP) allows getting data subsets of the variables to be plotted.

## Display of Plots
