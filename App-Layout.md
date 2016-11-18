## Tool windows

### Datasets 

Display and open datasets.

Comprises a 
* data store selector, 
* a dataset filter, 
* a dataset list and 
* a dataset details field.

The data store selector switches between the available data stores (=> Python `cate.core.io.DataStoreRegistry`).
The dataset filter quickly filters dataset by name, id, variable, facet
The dataset list displays all datasets of a data store. Datasets can be selected. Double-clicking _creates a new `load_dataset` operation_ in the current workspace.
A dataset has an icon (CCI!), text and numerous metadata properties.
The dataset info field displays the details (metadata) of the selected dataset. 

### Operations

Display available operations. 

Comprises a 
* a list mode switch
* an operation filter, 
* an operation list and 
* an operation details field.

The list mode switch has two modes
1. list operations and list the tags of an operation
2. list the tags and list the operations for each tag

The operation filter quickly filters operations by name or tag depending on the list mode switch.
The operation list displays all operations either by tag or operation (=> Python `cate.core.op.OperationRegistry`). Operations can be selected. Double-clicking _creates a new operation step_ in the current workspace.
A dataset has an icon (CCI!), text and numerous metadata properties.
The dataset info field displays the details (metadata) of the selected dataset. 

### Workspace

Display and edit current workspace and its workflow.

Comprises a 
* List of operations and their outputs (--> resources)
* List of resources and their producers (--> operation)
* Workspace details

### Layers

Displays list of layers in selected view.
List items can be switched on/off and can be expanded to show more layer info, e.g. legend info.
Layers can have an icon, title, etc.
Layers can be selected.

### Layer Details 

Display and edit details (properties) of selected layer.

### Credits 

Displays credits to data originator. Applies to used datasets and displayed imageries in a layer.

### Output

Console output from processing / operations (from Python backend)

