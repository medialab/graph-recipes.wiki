This recipe renders the network as a PNG image.

[Recipe code](https://github.com/medialab/graph-recipes/blob/master/app/recipes/deluxecanvas.js)

### Key settings

#### ```node_halo_range```

In this white halo around each node, only the edges tied to that node appear. This feature allows to have a better reading of nodes' connectivity in entangled areas.

The value is the pixel radius of the halo (in addition to the node radius). Set to 0 to disable. High value may produce unpleasant artifacts (see below).

Note that the halo is contained to a Voronoï cell around the node: the halo of two nodes never overlap.

Demo network with ```settings.node_halo_range = 0```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/pixeldeluxe_halo0.png?raw=true)

Demo network with ```settings.node_halo_range = 10```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/pixeldeluxe_halo10.png?raw=true)

Demo network with ```settings.node_halo_range = 100```:

![](https://github.com/medialab/graph-recipes/blob/master/app/assets/doc/pixeldeluxe_halo100.png?raw=true)

