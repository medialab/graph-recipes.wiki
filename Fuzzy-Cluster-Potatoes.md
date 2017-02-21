The Fuzzy Cluster Potatoes recipe renders a network and emphasizes high concentrations of nodes with the same value for a given attribute. It requires a categorical node attribute. Colors and highlighted areas are determined after this attribute.

[Recipe code](https://github.com/medialab/graph-recipes/blob/master/app/recipes/fuzzyclusters.js)

### Main settings

#### ```cluster_attribute```

Required. You can find node attributes with other recipes like "Attributes Tapas". It works well with an attribute with not too many different values.

Demo network with ```settings.cluster_attribute = "Language"```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/fuzzyclusters_language.png?raw=true)

Demo network with ```settings.cluster_attribute = "Category"```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/fuzzyclusters_category.png?raw=true)

#### ```width``` and ```height```

Can be raised for a higher definition image.

#### ```cluster_contour```

Set to true for a line around highlighted areas. Set to false for a blurry highlight.

Demo network with ```settings.cluster_contour = true```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/fuzzyclusters_contour.png?raw=true)

Demo network with ```settings.cluster_contour = false```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/fuzzyclusters_blurry.png?raw=true)
