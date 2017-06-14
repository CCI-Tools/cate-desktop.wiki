
1. One figure per view or multi-figure views?

* Open/close figures
  * One figure per view: The view system is used to open/close individual figures, which is already implemented. 
  * Multi-figure views: Must still implemented open / close. Maintain extra open/close state.
* Layout multiple figures, so that they can be compared to each other
  * One figure per view: The view system is used to layout individual figures views, which is already implemented. But users must arrange figure views.
  * Multi-figure views: Must implement grid / list view to arrange figures. Arrangement only includes figures of a view -> easier for users.
 

2. How to put multiple variables in one plot?

* Find out how we can combine figures in matplotlib.

Note that:
* Axes may come from multiple variables of the same dataset, or from variables of different datasets.
* Editing multiple individual line styles in one plot dialog is out of scope.

