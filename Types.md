Skript-Particle mirrors some types from SkBee, namely `quaternion`, `particle`, `dustoption`, `dusttransition`, and `vibration`. See SkBee for more information on these types.

***
## Custom Particle
```
customparticle[s]
```

Represents a particle with extra data, including offset, count, data, and more.

***
## Shape
```
shape[s]
```

Represents an abstract particle shape. E.g. circle, line, etc.

***
## Radial Shape
```
radial[ ]shape[s]
```

Represents an abstract particle shape that has a radius. E.g. circle, sphere, etc.

***
## Length/Width/Height Shape
```
lwh[ ]shape[s]
```

Represents an abstract particle shape that has a length, width, and/or height. E.g. cube, cylinder, ellipse, etc.

***
## Cutoff Shape
```
cutoff[ ]shape[s]
```

Represents an abstract particle shape that has a cutoff angle. E.g. arc, spherical cap, etc.

***
## Polygonal/Polyhedral Shape
```
poly[ ]shape[s]
```

Represents an abstract particle shape that is a polygon or polyhedron, with a side length and side count.
Irregular shapes are included in this category, but do not support changing either side count or side length.

***
## Shape Style
```
shape[ ]style[s]
```

Represents the way the shape is drawn. `Outlined` is a wireframe representation, `Surface` is filling in all the surfaces of the shape, and `Filled` is filling in the entire shape.

Options:
```
outline[d]
wireframe

surface
hollow

fill[ed]
solid
```
