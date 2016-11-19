### Requirement

To use [Cesium](http://cesiumjs.org/) with [React](https://facebook.github.io/react/) in cate-desktop we need to wrap a [Cesium.Viewer](https://cesiumjs.org/Cesium/Build/Documentation/Viewer.html) or
[Cesium.CesiumWidget](https://cesiumjs.org/Cesium/Build/Documentation/CesiumWidget.html) into a [React.Component](https://facebook.github.io/react/docs/react-component.html). We need a `CesiumComponent`.

### Challenge

Cesium.CesiumWidget holds a lot of state (layers, placemarks, perspective, terrain, imagery providers) which it renders into [HTML canvas element](http://www.w3schools.com/html/html5_canvas.asp). This doesn't seem to fit well with the React way of rendering the DOM, as both virtual DOM and real DOM elements are being destroyed once a React component is no longer part of the UI. This behavior is what we currently have when using Cesium in a blueprint  [Tabs](http://blueprintjs.com/docs/#components.tabs) component. If a new `Tab` is selected, the old `TabPanel` is no longer part of the UI. This will destroy the `CesiumComponent` and its containing Cesium canvas. When the Cesium `Tab` is clicked again, a new Cesium Viewer/Widget is created from scratch - with major performance impact.

### Strategies

Maybe this is a common problem in React, however I (Norman) have not yet found any valuable information of how to achieve the requirement. Here are some possible strategies to be investigated further: 

* *not tested* Exploit React's [Reconciliation](https://facebook.github.io/react/docs/reconciliation.html) algorithm to somehow let the Cesium widget/viewer instance survive DOM updates.
* *not tested* Cache Cesium widget/viewer instances and the related React container element (the JSX). Let  `CesiumComponent.render()` return cached instances. This may completely violate the React way of implementing components. 
* *not tested* Use React's Cache Cesium widget/viewer instances and the related React container element (the JSX). Let  `CesiumComponent.render()` return cached instances. This may completely violate the React way of implementing components. 
