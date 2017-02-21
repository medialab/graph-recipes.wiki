This recipe renders the network as a PNG image looking like a cloud. It is somewhat similar to a heat map but tends to go wider and around the space occupied by the nodes. It emphasizes the global silhouette of the network and is useful to provide a non-intrusive basemap.

[Recipe code](https://github.com/medialab/graph-recipes/blob/master/app/recipes/cloud.js)

Demo network with default settings:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/cloud_default.png?raw=true)

Demo network with tweaked settings:
```
// Cloud
settings.cloud_background_color = '#000000'
settings.cloud_border_color = '#112233'
settings.cloud_filling_color = '#000000'
settings.cloud_roundness = 0.005

// Nodes
settings.node_color = '#FFFFFF'
```

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/cloud_dark.png?raw=true)
