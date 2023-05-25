# Others
These are for whatever.

## Particle With Data
```
[%-number% [of]] %customparticle/particle% particle[s] [using %-itemtype/blockdata/dustoption/dusttransition/vibration/number%] [with offset %-vector%] [with extra %-number%] [with force]
```

Creates a particle with data. This is useful for creating particles with data such as dust options, dust transitions, vibrations, etc.
The particle can be created with a particle type, or a custom particle. If a custom particle is used, the particle will be cloned.
If a count is not specified, it will default to 1.

This syntax was based on SkBee's draw particle effect syntax, so please report any conflicts with SkBee immediately. There should not
be any conflicts, but there's always a risk.

**Examples:**
```
set {_particle} to electric spark particle with extra 0
set particle of {_shape} to dust particle using dustOption(red, 1) with force
```

***

## Drawn Shape
```
[the] drawn shape
```

Can be used in the `draw shape` section to modify the shape being drawn without affecting the original shape.

***

## Last Created Custom Particle
**WORK IN PROGRESS**
```
last created [custom] particle
```

Gets the last custom particle to be created by the custom particle section. Under development, may or may not work.

***

## Rotation
```
[the|a] rotation (from|around) [the] [vector] %vector% (with|by) [[the|an] angle [of]] %number% [degrees|radians]
```

Describes a rotation around a vector by a given angle. An alternative to the `axisAngle` and `quaternion` functions. Returns a quaternion.

**Examples:**
```
set {_rotation} to rotation around vector(1, 0, 0) by an angle of 90 degrees
set {_rotation} to a rotation around vector(1, 1, 1) by 1.57 radians
set {_rotation} to a rotation around {_vector} with angle 174 degrees
```

***

## Shape Copy
```
[a] cop(y|ies) of %shapes%
```

Returns a copy of the given shape. This is useful if you want a modified version of a shape without changing the original.

**Examples:**
```
set {_shape-2} to a copy of {_shape}
set {_shape} to a copy of a sphere with radius 1
```

# Constructors
These are for creating shapes.

## Particle Arc or Sector
```
[a[n]] [circular] (arc|sector) (with|of) radius %number% and [cutoff] angle [of] %number% [degrees|radians]",
[a[n]] [cylindrical] (arc|sector) (with|of) radius %number%(,| and) height %-number%[,] and [cutoff] angle [of] %number% [degrees|radians]"
```

Creates an arc or sector with the given radius and cutoff angle. The radius must be greater than 0 and the height, if given, must be positive.
The angle must be between 0 and 360 degrees. If the angle is 360 degrees, the shape will be a circle or cylinder.
An arc is a portion of the circle's circumference. A sector is a portion of the circle's area.

**Examples:**
```
set {_shape} to an arc with radius 10 and angle 45 degrees
set {_shape} to a circular sector of radius 3 and angle 90 degrees
set {_shape} to a sector of radius 3 and height 5 and angle 90 degrees
set {_shape} to a cylindrical sector of radius 1, height 0.5, and angle 45
```

***
## Particle Circle or Cylinder
```
[a] (circle|disc) (with|of) radius %number%
[a] [hollow|solid] (cylinder|tube) (with|of) radius %number% and height %number%
```

Creates a circle, disc, or cylinder shape with the given radius. The radius must be greater than 0 and the height cannot be negative.

**Examples:**
```
set {_shape} to circle with radius 10
set {_shape} to a disc of radius 3
set {_shape} to a solid cylinder with radius 3 and height 5
```

***
## Particle Cuboid
```
[a] [hollow|solid] cuboid (with|of) length %number%(,| and) width %number%[,] and height %number%",
[a] [hollow|solid] cuboid (from|between) %location/entity/vector% (to|and) %location/entity/vector%
```

Creates a cuboid from a length, a width, and a height, or from two corners.
The specified length, width, and height must be greater than 0. Length is the x-axis, width is the z-axis, and height is the y-axis.

When defining a cuboid from two corners, the corners can either be vectors or locations/entities.
You cannot use both vectors and locations/entities, but you can mix and match locations and entities.
When using locations, this is a shape that can be drawn without a specific location. It will be drawn between the two given locations.

**Examples:**
```
set {_shape} to a solid cuboid with length 10, width 10, and height 10
set {_shape} to a hollow cuboid from vector(-5, -5, -5) to vector(5, 5, 5)
draw a cuboid from player to player's target
```

***
## Particle Ellipse or Elliptical Cylinder
```
[a[n]] [solid|filled] (ellipse|oval) (with|of) radi(i|us) %number% and %number%
[a[n]] [hollow|solid] elliptical (cylinder|tube) (with|of) radi(i|us) %number%(,| and) %number%[,] and height %number%
```

Creates a ellipse, elliptical disc, or elliptical cylinder shape with the given radii. The radii must be greater than 0.
The first radius is the x radius, and the second radius is the z radius. These are relative to the shape's rotation,
so they only correspond exactly to the x and z axes if the shape is not rotated.

NOTE: Very eccentric elliptical discs/sectors (those with a large difference between the x and z radii) may have many more particles than expected. Be careful.

**Examples:**
```
set {_shape} to oval with radii 10 and 3
set {_shape} to a solid ellipse of radius 3 and 5
set {_shape} to a hollow elliptical cylinder with radii 3 and 6 and height 5
```

***
## Particle Ellipsoid
```
[a[n]] [outlined|wireframe|hollow|solid|filled] ellipsoid (with|of) radi(i|us) %number%(,| and) %number%[,] and %number%
```

Creates a ellipsoid shape with the given radii. The radii must be greater than 0.
The first radius is the x radius, and the second is the y radius, and the last is the z radius.
These are relative to the shape's rotation, so they only correspond exactly to the world axes if the shape is not rotated.

Note that this shape is modified using the Length/Width/Height modifiers, not the Radius modifier. This means the length/width/height
of the shape will be twice the radius in each direction. Length is the x axis, width is the z axis, and height is the y axis.

NOTE: Very eccentric solid ellipsoids (those with a large difference between the radii) may have many more particles than expected. Be careful.

**Examples:**
```
set {_shape} to ellipsoid with radii 10, 3, and 8
set {_shape} to a solid ellipsoid of radius 3 and 5 and 6
set {_shape} to a hollow ellipsoid with radii 3, 6 and 5
```

***
## Particle Elliptical Arc or Sector
```
[an] elliptical (arc|sector) (with|of) radi(i|us) %number%(,| and) %number%[,] and [cutoff] angle [of] %number% [degrees|radians]
[an] elliptical [cylindrical] (arc|sector) (with|of) radi(i|us) %number%(,| and) %number%(,| and) height %-number%[,] and [cutoff] angle [of] %number% [degrees|radians]
```

Creates an elliptical arc or sector with the given radii and cutoff angle. The radii must be greater than 0 and the height, if given, must be positive.
The angle must be between 0 and 360 degrees. If the angle is 360 degrees, the shape will be a ellipse or elliptical cylinder.
An arc is a portion of the ellipse's circumference. A sector is a portion of the ellipse's area.

NOTE: Very eccentric elliptical sectors (those with a large difference between the x and z radii) may have many more particles than expected. Be careful.

**Examples:**
```
set {_shape} to an elliptical arc with radii 10 and 3 and cutoff angle of 90 degrees
set {_shape} to a elliptical sector of radius 3 and 5 and cutoff angle of 45 degrees
set {_shape} to a elliptical cylinder with radii 3 and 5, height 10, and cutoff angle of 3.1415 radians
```

***
## Particle Helix / Spiral
```
[a[n]] [solid] [[(counter|anti)[-]]clockwise] (helix|spiral) (with|of) radius %number%[,] [and] height %number%[[,] [and] winding rate [of] %-number% [loops per (meter|block)]]
```
Creates a helix or spiral shape with the given radius and height. The radius and height must be greater than 0.
The winding rate is the number of loops per meter or block. If omitted, the winding rate will be 1 loop per block.
The height of the helix can be manipulated through both the length and height expressions.

**Examples:**
```
set {_shape} to helix with radius 10 and height 5
set {_shape} to a spiral with radius 3 and height 5 and winding rate of 2 loops per meter
set {_shape} to a solid anti-clockwise helix with radius 3, height 5, winding rate 1
```

***
## Particle Line
```
[a] line (from|between) %location/entity/vector% (to|and) %location/entity/vector%
[a] line (in [the]|from) direction %vector% [(and|[and] with) length %number%]
```

Creates a line shape between two points, or in a direction for a given length. The length must be greater than 0.

When defining a line from two points, the points can either be vectors or locations/entities.
You cannot use both vectors and locations/entities, but you can mix and match locations and entities.

When using locations, this is a shape that can be drawn without a specific location. It will be drawn between the two given locations.
If using vectors, or a direction and length, the shape does require a location to be drawn at.

**Examples:**
```
set {_shape} to line from vector(0, 0, 0) to vector(10, 10, 10)
set {_shape} to a line in direction vector(1, 1, 1) and length 10
draw a line from vector(0, 0, 0) to vector(10, 10, 10) at player

# note that the following does not require a location to be drawn at
draw a line from player to player's target
```

***
## Particle Rectangle
```
[a] [solid|filled] [xz|xy|yz] rectangle (with|of) length %number% and width %number%",
[a] [solid|filled] [xz|xy|yz] rectangle (from|with corners [at]) %location/entity/vector% (to|and) %location/entity/vector%
```
Creates a rectangle from a length and a width, or from two corners. The length and width must be greater than 0.

When defining a rectangle from two corners, the corners can either be vectors or locations/entities.
You cannot use both vectors and locations/entities, but you can mix and match locations and entities.
When using locations, this is a shape that can be drawn without a specific location. It will be drawn between the two given locations.

Note that the rectangle defaults to the xz plane, or parallel to the ground, with x being width and z being length.
You can change this to the xy or yz plane by using the 'xy' or 'yz'. In all cases, the first axis is length and the second is width.

**Examples:**
```
set {_shape} to rectangle with length 10 and width 5
set {_shape} to a yz rectangle from vector(0, 0, 0) to vector(10, 10, 10)
draw a rectangle with length 10 and width 5 at player

# note that the following does not require a location to be drawn at
draw a rectangle from player to player's target
```

***
## Particle Regular Polygon
```
[a] [solid|filled] regular polygon with %number% sides and radius %number%",
[a] [solid|filled] regular polygon with %number% sides and side length %number%",
[a[n]] [solid|filled] ([equilateral ]triangle|square|pentagon|hexagon|heptagon|octagon) with radius %number%",
[a[n]] [solid|filled] ([equilateral ]triangle|square|pentagon|hexagon|heptagon|octagon) with side length %number%
```

Creates a regular polygon with the given number of sides and radius. The number of sides must be at least 3.
The radius must be greater than 0.

This shape can have its height set to turn it into a prism. There are plans to add an expression for creating a regular prism directly.

**Examples:**
```
set {_shape} to a regular polygon with 5 sides and radius 10
set {_shape} to a solid regular polygon with 6 sides and side length 3
draw a triangle with side length 5 at player
```

***
## Particle Irregular Polygon
```
[a] [2d] polygon (from|with) [vertices|points] %vectors/locations% [and height %-number%]
```

Creates an irregular polygon from a list of vectors or locations. If locations are used, the polygon can be drawn without giving a specific location to draw at.
The height of the polygon will be the height between the lowest and highest points. It can also be set with the optional height parameter.

Irregular polygons currently only support the wireframe style. Also, they do not currently support Dynamic Locations like lines and cuboids do.

**Examples:**
```
set {_shape} to a polygon with points vector(0, 0, 0), vector(1, 0, 0), and vector(1, 1, 1)
set {_shape} to a 2d polygon from points vector(0,0,1), vector(1,0,1), vector(0,0,-1) and height 0.5
```

***
## Particle Regular Polyhedron
```
[a[n]] [outlined|hollow|solid] (tetra|octa|icosa|dodeca)hedron (with|of) radius %number%
```

Creates a regular polyhedron shape with the given radius. The radius must be greater than 0.
Valid polyhedra are tetrahedra (4 faces), octahedra (8), dodecahedra (12), and icosahedra (20). Cubes were omitted to prevent conflicts with the cuboid shape.

Polyhedra currently do not support the particle count expression, only particle density.

**Examples:**
```
set {_shape} to a tetrahedron with radius 1
set {_shape} to a solid icosahedron with radius 2
draw a tetrahedron with radius 5 at player
```

***
## Particle Sphere
```
[a] [solid] sphere (with|of) radius %number%
```

Creates a sphere shape with the given radius. The radius must be greater than 0.
Default style is a hollow sphere, but you can use the 'solid' tag to make it solid.

This expression uses the fibonacci style of sphere to spread out points. There are plans to add icospheres as well as the basic sphere composed of circles.

**Examples:**
```
set {_shape} to sphere with radius 3
set {_shape} to solid sphere with radius 10
```

***
## Particle Spherical Cap
```
[a] spherical (cap|sector) (with|of) radius %number% and [cutoff] angle [of] %number% [degrees|radians]
```

Creates a spherical cap or spherical sector shape with the given radius and cutoff angle. The radius must be greater than 0.
The angle must be between 0 and 180 degrees. If the angle is 180 degrees, the shape will be a sphere.
A spherical cap is a portion of the surface of a sphere. A spherical sector, or spherical cone, is essentially a cone with a rounded base.

This expression uses the fibonacci style of sphere to spread out points.

**Examples:**
```
set {_shape} to spherical cap with radius 10 and angle 45 degrees
set {_shape} to a spherical sector of radius 3 and angle 90 degrees
```

***
## Particle Heart
```
[a] [solid] heart [shape] (with|of) width %number%[,] [and] length %number%[[,] [and] eccentricity %-number%]
```

Creates a heart shape with the given width and height, and optionally eccentricity. The width (x) and length (z) must be greater than 0.
The eccentricity defaults to 3, but must be at least 1. This determines how round/pointy the heart is. Values between 1 and 5 are recommended.
Note that the width and length are not exact, but they're roughly the width and length of the heart.
Finally, this shape does not support the particle count expression and its particle density is not uniform. If anyone knows a good way to compute the complete elliptic integral of the second kind, please let me know.

**Examples:**
```
set {_heart} to heart with width 5 and length 4
set {_heart} to heart shape with width 5, length 7, and eccentricity 2
draw a heart of width 2 and length 2 at player
```

***
## Particle Star
```
[a] [solid] star with %number% points(,| and) inner radius %number%[,] and outer radius %number%
```

Creates a star shape with the given number of points, inner radius, and outer radius. The number of points must be at least 2, and the inner and outer radii must be greater than 0.
Note that "points" in this context is referring to the tips of the star, not the number of particles.

**Examples:**
```
set {_shape} to star with 5 points, inner radius 1, and outer radius 2
draw a star with 4 points, inner radius 2, and outer radius 4 at player
```

# Properties
These are for modifying shapes.

## Helix Winding Rate
```
winding rate of %shapes%
%shapes%'[s] winding rate
```

Gets or sets the winding rate of a helix. The winding rate is the number of times the helix wraps around the axis per block.
The default winding rate is 1 loop per block, which delete or reset will set it to. The winding rate must be positive and non-zero.

**Examples:**
```
set {_helix} to helix with radius 5, height 10, and winding rate 2 loops per block
set winding rate of {_helix} to 1
set winding rate of {_helix} to 1/10
set winding rate of {_helix} to 10.4
```

***

## Shape Cutoff Angle
```
cutoff angle of %shapes%
%shapes%'[s] cutoff angle
```

The cutoff angle of a shape in degrees. This determines the portion of the whole shape that will be drawn in shapes like arcs and spherical caps. For example, a cutoff angle of 90 on an arc will create a quarter of a circle.

Note that an arc can range from 0 to 360 degrees, while a spherical cap can range from 0 to 180 degrees.

**Examples:**
```
set {_shape}'s cutoff angle to 90
set cutoff angle of {_shape} to 180
reset {_shape}'s cutoff angle
```

***

## Shape Locations
```
[particle] locations of %shapes% [[centered] %direction% %location%]
```

Returns all the locations that particles would be spawned at if the shape was centered at the given location.
If you want the vectors relative to the center of the shape, use the `shape points` expression.

**Examples:**
```
set {_locations::*} to locations of (circle of radius 10) centered at player
teleport player to random element of {_locations::*}

# drawing the shape yourself: (skbee particle syntax)
draw 1 dust using dustOptions(red, 1) at (locations of (circle of radius 10) centered at player)
```

***

## Shape Length/Width/Height
```
[shape] (length|width|height) of %shapes%
%shapes%'[s] [shape] (length|width|height)
```

The length, width, or height of a shape. Changing this will change the size of the shape. Resetting or deleting it will set it back to the default value of 1.
Be sure to use `shape length` instead of just `length` to avoid conflicts with Skript's length of text syntax.

**Examples:**
```
set {_shape}'s shape length to 5
set {_shape}'s width to 5
set {_shape}'s height to 5
reset {_shape}'s shape length
reset {_shape}'s width
add 6 to {_shape}'s height
```

***

## Normal Vector of Shape
```
normal [vector] of %shapes%
%shapes%'[s] normal [vector]
```

Returns the normal vector of a shape. This, by default, is the vector (0, 1, 0) which points directly up.
If the shape is rotated, this will be the vector that is pointing up after the rotation. Treat it as what the shape thinks is "up".
Changing this will rotate the shape accordingly. Resetting or deleting it will set it back to the default orientation.

**Examples:**
```
set {_shape}'s normal vector to vector(1, 0, 0)
set {_v} to {_shape}'s normal
reset {_shape}'s normal vector
```

***

## Shape Offset
```
offset [vector] of %shapes%
%shapes%'[s] offset [vector]
```

Returns the offset vector of a shape. This is the vector that is added to the location of the shape before drawing.
Changing this will move the shape accordingly. Resetting or deleting it will set it back to the default offset of (0, 0, 0).

**Examples:**
```
set {_shape}'s offset vector to vector(1, 0, 0)
set offset of {_shape} to vector(0, 10, 0)
reset {_shape}'s offset vector
```

***

## Shape Orientation
```
orientation of %shapes%
%shapes%'[s] orientation
```

The orientation of a shape. This is the rotation that is applied to the shape before drawing.
Changing this will rotate the shape accordingly. Resetting or deleting it will set it back to the default orientation of (0, 0, 0, 1).
The expression returns a quaternion. You can use the quaternion and axis angle functions or the rotation expression to create an orientation.

**Examples:**
```
set {_shape}'s orientation to quaternion(0, 0, 0, 1)
set {_shape}'s orientation to axisAngle(90, 0, 1, 0)
set {_shape}'s orientation to {_shape2}'s orientation
reset {_shape}'s orientation
```

***

## Shape Particle
```
[custom] particle of %shapes%
%shapes%'[s] [custom] particle
```

The particle of a shape. This is the particle that the shape uses to draw itself.
Changing this will change the particle of the shape. Resetting or deleting it will set it back to the default particle (flame).
You can set the particle to any base or custom particle.

**Examples:**
```
set {_shape}'s particle to flame
set {_shape}'s particle to 1 of electric spark with extra 0
reset {_shape}'s particle

create a new custom particle:
    particle: soul fire flame
    extra: 0.5
    force: true
set {_shape}'s particle to the last created particle
```

***

## Shape Particle Density / Particle Count
```
particle (density|count) of %shapes%
%shapes%'[s] particle (density|count)
```

The density at which particles are spawned in a shape. This is in "particles per meter" (ppm), and defaults to 4.
Be careful with this property, as it can cause lag if set to a high number. It's recommended to not go above 20 or so for this reason. 1000 ppm is the maximum value.
Keep in mind that this value scales with dimensions. A 1 meter line with a density of 20 will spawn 20 particles, but a 1 meter cube with a density of 20 will spawn 8,000 particles (2,400 if hollow).
Also, be aware that this may not be exact. Some shapes, like cuboids, will tweak the density a bit to ensure particles land exactly on the borders of the shape.

This syntax also supports setting the particle count directly, which is the amount of particles spawned in a shape.
Note that this is NOT exact. The actual amount of particles spawned will be the closest multiple of the particle count to the amount of particles needed to draw the shape.
For example, if the particle count of a solid cube is set to 100, the actual amount of particles spawned will be 125, which is the nearest cubic number.
The returned value of this expression will always be the accurate amount of particles spawned in a shape.

Changing this will change the particle density or count of the shape. Resetting or deleting it will set it back to the default density (4).

**Examples:**
```
set {_shape}'s particle density to 10
set {_shape}'s particle count to 100
reset {_shape}'s particle density
reset {_shape}'s particle count
```

***

## Shape Points
```
points of %shapes%
%shapes%'[s] points
```

Returns all the vectors from the center of the shape to the various points particles would be drawn at.
If you want the locations of the particles, it's advised use the 'shape locations' expression rather than doing it yourself.

**Examples:**
```
set {_vectors::*} to points of (circle of radius 10)
teleport player to (player ~ random element of {_vectors::*})

set {_randomVectorInEllipsoid} to random element of points of (solid ellipsoid of radius 10, 5, 2)
```

***

## Shape Radius
```
radius of %shapes%
%shapes%'[s] radius
```

The radius of a shape. For circular or spherical shapes, this is the distance from the center to the edge.
For shapes like regular polygons, this is the distance from the center to a corner.
Changing this will change the size of the shape. Resetting or deleting it will set it back to the default radius of 1.

**Examples:**
```
set {_shape}'s radius to 5
set radius of {_shape} to 10
reset {_shape}'s radius
```

***

## Shape Relative Axis
```
(relative|local) (x|y|z)(-| )axis of %shapes%
%shapes%'[s] (relative|local) (x|y|z)(-| )axis
```

Returns the relative axis of a shape. These are the x, y, z axis of the shape AFTER rotation.
These are meant to be used to work within the rotated frame of reference of the shape.

**Examples:**
```
set {_vX} to {_shape}'s relative x axis
set {_vY} to {_shape}'s relative y axis
set {_vZ} to {_shape}'s relative z axis
rotate shape {_shape} around {_vy} by 90 degrees

set {_vY-offset} to {_shape}'s relative y axis ++ {_shape}'s relative z axis
rotate shape {_shape} around {_vY-offset} by 60 degrees
```

***

## Shape Scale
```
scale of %shapes%
%shapes%'[s] scale 
```

Returns the scale of a shape. This is will scale the shape up or down accordingly, with respect to its center.
This does not affect the number of particles drawn, so a scaled up shape will look more sparse. A negative scale will flip the shape inside-out.
Changing this will scale the shape accordingly. Resetting or deleting it will set it back to the default scale of 1.

**Examples:**
```
set {_shape}'s scale to 2
set scale of {_shape} to 0.5
set scale of {_shape} to 2 * (scale of {_shape})
reset {_shape}'s scale
```

***

## Shape Side Length - Polygonal/Polyhedral
```
side length of %shapes%
%shapes%'[s] side length
```

Returns the side length of a polygonal/polyhedral shape. This determines how long each side of the shape is.
Changing this will change the side length of the shape accordingly. Likewise, this changes the radius of the shape.
Resetting this will set the side length to the default value of 1 and non-positive values will be set to 0.001.

Note that changing this property will not affect custom polygons, only regular polygons and polyhedrons.

**Examples:**
```
set side length of {_shape} to 5
set {_shape}'s side length to 6
send side length of {_shape}
```

***

## Shape Side Count - Polygonal/Polyhedral
```
side[s| count] of %shapes%
%shapes%'[s] side[s| count]
```

Returns the number of sides of a polygonal or polyhedral shape. This determines how many sides the shape has.
Changing this will change the number of sides of the shape accordingly, with a minimum of 3.

Note that custom polygons will return their side count, but will not be affected by this expression.
Polyhedrons will return their face count, and can only be set to 4, 8, 12, or 20.

**Examples:**
```
set sides of {_shape} to 5
set {_shape}'s side count to 6
send sides of {_shape}
```

***

## Shape Style
```
style of %shapes%
%shapes%'[s] style
```

Returns the style of a shape. This determines how the shape is drawn. See the shape style type for more information.
Changing this will change the style of the shape accordingly.

**Examples:**
```
set style of {_shape} to solid
set {_shape}'s style to wireframe
set style of {_shape} to hollow
```

***

## Star Points
```
star points of %shapes%
%shapes%'[s] star points
```

Returns the number of points on a star. This is the number of points on the star, not the number of particles drawn.
Changing this will change the number of points on the star. The number of points must be at least 2.

**Examples:**
```
set {_shape}'s star points to 5
set star points of {_shape} to 10
set star points of {_shape} to 2 * (star points of {_shape})
```

***

## Star Inner/Outer Radius
```
(inner|outer) radius of %shapes%
%shapes%'[s] (inner|outer) radius
```

Returns the inner or outer radius of a star. The inner radius is the distance from the center of the star to the innermost points, and likewise the outer radius is the distance to the tips of the star.
Changing this will change the size of the star. Both radii must be greater than 0.

**Examples:**
```
set {_star} to a star with 5 points, inner radius 1, and outer radius 2
set {_star}'s inner radius to 2
set {_star}'s outer radius to 3
```