# Display Object Extensions

### PIXI.Sprite.localWidth, PIXI.Sprite.localWidth : *Number*

These properties represent the width and height as measured internally. 
- These are light calculations

### PIXI.Sprite.getLocalCenter(point) : *Pixi.Point*

Gets the local (internal) coord of the center point of the sprite.
- Calculation takes into account anchor position.
- Children display objects are not taken into account.

Arguments:
- `point` (PIXI.Point, optional) Optional Point to store the result

### PIXI.Sprite.getLocalCornerPos(hozAlign, vertAlign, point) : *Point*
Gets the local (internal) coord of the specified corner of sprite.
- Calculation takes into account anchor position.

Arguments:
- `hozAlign` (Number) Horizontal corner designation. (-1 = left, 0 = center, 1 = right)
- `vertAlign` (Number) Vertical corner designation. (-1 = top, 0 = middle, 1 = bottom)
- `point` (PIXI.Point, optional) Optional Point to store the result

### PIXI.Sprite.hitTestRect(globalPosition) : *Boolean*

Returns whether global point is over a given rectangular sprite, regardless of rotation or anchor point.

Arguments:
- `globalPosition` (PIXI.Point) The global position to perform the test.

### PIXI.Sprite.hitTestEllipse(globalPosition) : *Boolean*

Returns whether global point is over a given elliptical (or circular) sprite, regardless of rotation or anchor point.

Arguments:
- `globalPosition` (PIXI.Point) The global position to perform the test.


### PIXI.Sprite.enterTestRect(startPosGlobal, endPosGlobal, global, checkMidpoint) : *Object*

Reports if travel from start point to end point enters rect boundary of given sprite, regardless of rotation or anchor point. If intersection occurred returns local (internal) position of intersection as well as surface normal angle at that point.

Arguments:
- `startPosGlobal` (PIXI.Point) The global starting position.
- `endPosGlobal` (PIXI.Point) The global finishing position.
- `global` (Boolean, default:true) Whether to return the result in global coord scope instead of local
- `checkMidpoint` (Boolean, default:false) If `true` will also check midpoint between start and end positions if end position is not over rect. 

Returns:
- (Object)
  - `hit` (Boolean) Whether the sprite was entered.
  - `intersectionPos` (PIXI.Point, optional) The location of the intersection (if any)
  - `surfaceNormalAngle` (Number, optional) The surface normal angle at the intersection (if any) point, in degrees.

### PIXI.Sprite.enterTestEllipse(startPosGlobal, endPosGlobal, global, checkMidpoint) : *Object*

Reports if travel from start point to end point enters elliptical (or circular) boundary of given sprite, regardless of rotation or anchor point. If intersection occurred returns local (internal) position of intersection as well as surface normal angle at that point.

Arguments:
- `startPosGlobal` (PIXI.Point) The global starting position.
- `endPosGlobal` (PIXI.Point) The global finishing position.
- `global` (Boolean, default:true) Whether to return the result in global coord scope instead of local
- `checkMidpoint` (Boolean, default:false) If `true` will also check midpoint between start and end positions if end position is not over ellipse. 

Returns:
- (Object)
  - `hit` (Boolean) Whether the sprite was entered.
  - `intersectionPos` (PIXI.Point, optional) The location of the intersection (if any)
  - `surfaceNormalAngle` (Number, optional) The surface normal angle at the intersection (if any) point, in degrees.

### PIXI.DisplayObject.prototype.angleToGlobal : *Number*

Converts degree angle from local coord space to global.

Arguments:
- `localAngle` (Number) The local angle, in degrees.

Returns:
- (Number) The global angle, in degrees.

### PIXI.DisplayObject.prototype.angleToLocal : *Number*

Converts degree angle from global coord space to local.

Arguments:
- `localAngle` (Number) The global angle, in degrees.

Returns:
- (Number) The global local, in degrees.

### PIXI.DisplayObject.bringToFront(),  PIXI.DisplayObject.sendToBack()

Methods for controlling the stack order of display objects relative to their parent.

### PIXI.Sprite.setPivotWithoutMoving(pivotX, pivotY)

Applies the supplied pivot without moving the position of the sprite, even if the sprite is rotated.

Arguments:
- `pivotX` (Number) 
- `pivotY` (Number) 

## *Graphics*

### Graphics.dashedLineTo(from, to, dash, gap, offsetPercentage) 

A drop in replacement for `Graphics.lineTo` that plots dashed lines.

Arguments:
- `from` (PIXI.Point) Starting point
- `to` (PIXI.Point) End point 
- `dash` (Number) Dash distance
- `gap` (Number) Gap distance
- `offsetPercentage` (Number, optional) Optional offset percentage (0.0-1.0) of dash pattern. Percentage is applied to the sum of `dash` + `gap`.

### PIXI.DisplayObject.adjustForParentScale()

Will adjust child display object to retain the same scale despite the scale applied to its parent.
- Will throw an error if display object has not got a parent.

### PIXI.DisplayObject.debugStack()

Outputs to the console a visualisation of the child display object stack nest.

Example output:
```
test_6388719
============
- btns
  - btn_1
  - btn_0
- archer
  - head
    - head_c
  - body
- ground
```

### Math.sinDeg(angle)

A `Math.sin` replacement that accepts a degree angle input instead of radians.

Arguments:
- `angle` (Number) Angle in degrees

Returns:
- (Number) The sine of the given number.

### Math.cosDeg(angle)

A `Math.cos` replacement that accepts a degree angle input instead of radians.

Arguments:
- `angle` (Number) Angle in degrees

Returns:
- (Number) The cosine of the given number.
