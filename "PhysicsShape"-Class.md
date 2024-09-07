### Create a object:
`object = PhysicsShape(points, x, y, screen=splash, initvx=0.0, initvy=0.0, initva=0.0, vmax=3)`

initvx is initial X velocity

initvy is initial y velocity

initva is initial acceleration

vmax is make velocity

### Rotate a object
`object.rotate(angle)`

Where angle is in degrees
### Set object rotation
`object.rotation(angle)`

Where angle is in degrees

### Accelerate a object
`object.accelerate(amount, angle=None)`

amount is the amount it will move

angle is direction it will accelerate in

if `angle=None` object will accelerate in the direction its pointing in

### Get BBOX of an object
`object.bbox()`

Returns the opposite corners of the bounding box for collision

### Detect collision between objects
`object.collidesWith(object2)`

returns Boolean (True or False) 

### Screenwrap
`object.screenWrap()`

If object goes of screen clip to other side of screen. 

### Update objects position
`object.updatePosition`

Updates the objects position after being translated


