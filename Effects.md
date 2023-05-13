### Draw Particle - Skript-Particle
```
draw %customparticles% %directions% %locations% [(for|to) %-players%]
```

Draws a particle at a location. Syntax inspired by SkBee, so bee careful not to get the two confused.
If you run into conflicts with SkBee, which you shouldn't, please report it immediately.

**Examples:**
```
draw flame particle at player
draw 10 of dust particle using dustOption(red, 1) at player for player
```

***
### Rotate Shape
```
rotate shape[s] %shapes% around [relative|local] (%-vector%|(x|y|z)(-| )axis) by %number% [degrees|radians]
rotate shape[s] %shapes% (by|with) [rotation] %quaternion%"
```

Rotates shapes around a given axis by a given angle. The axis can be specified as a vector or as a single axis (x, y, or z).
By default, the rotation is done in degrees.

The axis can also be specified as a local or relative axis, which rotate relative to the shape's current rotation.
For example, you can rotate a shape around the global y axis, or around the shape's local y axis.

**Examples:**
```
rotate shape {_shape} around x axis by 90 degrees
rotate shape {_shape} around vector(0, 1, 0) by 1.4 radians
rotate shape {_shape} around local y axis by 90
```

***
### Toggle Axes
```
(show|hide) [local] [and] [global] axes of [shape[s]] %shapes%
```

Toggles the visibility of the local and/or global axes of a shape.
When on, the shape will also draw its local and/or global axes when drawn.
This is intended for debugging purposes.

**Examples:**
```
show local axes of {_shape}
hide global axes of {_shape}
hide local and global axes of {_shape}
show local axes of {_shape} and {_shape2}
```
