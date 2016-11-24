This page describes how the source tree of cate-desktop is organised.

There are many ways to structure React/Redux based applications. We decided to structure the source tree according to *features* rather than *type*. To explain the difference, here is a source tree structured by type as suggested by many authors:

    src/
    | components/
    | containers/
    | actions/
    | stores/
    | reducers/
    | ...

Here by features

    src/
    | operation/
    | datasets/
    | workspace/
    | layers/
    | analysis/
    | ...

The advantages of a feature based structure are as follows

* A feature can be easily identified as an independent, pluggable module. While implementing a new feature, developers stay in "their" sub-directory.
* Software usually grows because new features are added. In a type-oriented structure, new features will contribute to all sub_directories, which makes it hard to keep things together and to view them as one unit.
* A feature-oriented structure can still have a type-oriented sub-structure, for which we can define the allowed and forbidden dependencies.



The project structure described here is based on the ideas provided in the article [How to better organize your React applications?](https://medium.com/@alexmngn/how-to-better-organize-your-react-applications-2fd3ea1920f1).
