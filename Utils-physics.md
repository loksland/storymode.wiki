# physics - Physics Utility

Handles translation between matter.js and Pixi coord space.

**matter.js**
https://brm.io/matter-js/

**Requirements**
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/matter-js/0.17.1/matter.min.js" integrity="sha512-3CP+e7z5ieYYTIyvRvV3eGVYR67yXg5V2mWfg8pEJJd2mlh8tG/cnDv5scTmRztEYHTksBlpPOmxFOiMtHfZdQ==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

## Overview 

- For better results `PIXI` display objects are to sync to `matter.js` bodies, rather than the other way around.

## physics.JRender Class

- Is the primary class for handling translation of `matter.js` coord space to Pixi coord space.
- Manages inter positional syncing of display object & physics body pairs via `JSyncLink` class instances
- It is handed to the `JRunner` instance for queuing rendering

### Properties 

**jrender.mouseElement** Returns the appropriate HMTL element to supply to the constructor of the `matter.js` Mouse.

Example:
```js
this.mouse = Mouse.create(this.jrender.mouseElement);
```
**jrender.valueModifiers** (object, default=`{x:0.0, y:0.0}`) Optionally set (or animate) `x` and `y` offsets for any link syncing calculations. These values are in the `matter.js` coordinate system.

**jrender.links** (object) Get access to any previously added sync links through this object. Eg `jrender.links.my_link_label`;

### Methods

**jrender.constructor(options)** 

- **options** (object, optional) the configuration object.
  - *ptsPerMeterFactor* (float, optional, default=1.0) adjust the relationship between art points and `matter.js` units. Lower tends to be faster, higher tends to be slower.
  
Example:
```js
const {..., physics} = require(`storymode`);
// Create jrender instance:
this.jrender = new physics.JRender({ptsPerMeterFactor:0.5});
```

**jrender.addSyncLink(label, from, to, syncProps = null, valueModifiers = null)** 
- *label* (string) a unique string with which to reference the link
- *from* (body) a `matter.js` physics body that would lead the sync
- *to* (display object) a `PIXI` display object to follow the `from` body.
- **syncProps** (object) allows custom control over what properties are synced.
  - If all syncProps are false, the remaining are assumed true
  - If any sync props are true, the remaining are assumed false.
  - `x` (float)
  - `y` (float)
  - `rotation` (boolean)
  - `scale` (float)
- **valueModifiers** (object) these will be applied to the property sync and can be animated. 
  - The values are in `matter.js` meters
  - The rotation is in degrees.
  - `x` (float, default=0.0)
  - `y` (float, default=0.0)
  - `rotation` (float, default=0.0)
  - `scale` (float, default=0.0)

**jrender.adjustMouseToStage(mouse)**

Adjusts a `matter.js` mouse instance to match the current stage dimensions.

- *mouse* (Matter.Mouse) `matter.js` mouse instance
  
Example:
```js
this.mouse = Mouse.create(this.jrender.mouseElement); // window.document.querySelector('canvas'));
this.jrender.adjustMouseToStage(this.mouse);
// ...
shouldReloadOnStageResize(stageW, stageH){
  // ...
  this.jrender.adjustMouseToStage(this.mouse);
  return false;
}
```

**jrender.dispose()** 

This method needs to be called to clean up references.

Example:
```js
dispose(){
  
  this.jrender.dispose();
  this.jrender = null;
  
  // ...
}
```

### Utility Methods

**dispoToBodyDef(dispo)** Convert PIXI display object to a `matter.js` body definition. 
Returns:
- *bodyDef* (object) A object with `cx`,`cy`,`width`,`height` properties in physics engine coords with which to create a `matter.js` body

**txInfoToBodyDef(txInfo)** Convert `storymode` `txInfo` (or string `txPath`) to a `matter.js` body definition. 
Returns:
- *bodyDef* (object) A object with `cx`,`cy`,`width`,`height` properties in physics engine coords with which to create a `matter.js` body

**rectToBodyDef(rect)** Convert PIXI rect in screen coords to a `matter.js` body definition. 
Returns:
- *bodyDef* (object) A object with `cx`,`cy`,`width`,`height` properties in physics engine coords with which to create a `matter.js` body

**jrender.artPtsToPhysMtrs(artPts)** Converts PSD art pts measurement to the physics engine coordinate space meters.

**jrender.physMtrsToArtPts(physMtrs)** Converts physics engine coordinate space meters measurement to PSD art pts.

**jrender.screenXToPhysMtrs(screenX)** Covert screen x pt position to physics engine coordinate space meters.

**jrender.screenYToPhysMtrs(screenY)** Covert screen y pt position to physics engine coordinate space meters.

**jrender.screenPtsToPhysMtrs(screenPts)** Covert screen pts (css) measurement to physics engine coordinate space meters.

**jrender.physMtrsToScreenPts(physMtrs)** Covert physics engine coordinate space meters measurement to screen pts (css).

## physics.JSyncLink Class

Created and stored in the `JRender` Class. Represents a relationship between a display object and a `matter.js` physics body. 

Example:
```js 
this.jrender.link.ball_0.autoSync = false;
this.jrender.link.ball_0.from.isStatic = true;
````

### Properties 
- **syncEnabled** (boolean, default=`true`) whether the runner will update the  
  display object to match to the `matter.js` physics body every frame.
- **from** (body) a `matter.js` physics body that would lead the sync
- **to** (display object) a `PIXI` display object to follow the `from` body.
- **syncProps** (object) allows custom control over what properties are synced.
  - `x` (float)
  - `y` (float)
  - `rotation` (boolean)
  - `scale` (float)
- **valueModifiers** (object) these will be applied to the property sync and can be animated. 
  - `x` (float)
  - `y` (float)
  - `rotation` (boolean)
  - `scale` (float)

### Methods

**physics.JLink.syncToBody()**

Updates the display object to match to the `matter.js` physics body based on `syncProps`.

**physics.JLink.syncToDispo()**

Updates the `matter.js` physics body to match to the display object based on `syncProps`.

## physics.JRunner Class

- Handles the link between the Pixi timer and `matter.js` time.
- Handles the `matter.js` engine time update

### Properties 

- *renders* (array) list of renders associated with the runner.

### Methods

**jrunner.constructor(engine,jrender,onRender,options)** 

- *engine* (Matter.Engine) `matter.js` engine instance 
- *jrender* (physics.JRender) `JRender` class instance
- *onRender* (function, optional) function to be fired every render, immediately after the `render.drawRender()` is called. 
- *options* (object, optional) the configuration object.
  - *fixedTimestep* (boolean, optional, default=false) whether the engine time will be updated dependant on the frame rate 
    - If timing is fixed, then the apparent simulation speed will change depending on the frame rate (but behaviour will be deterministic).
    - If the timing is variable, then the apparent simulation speed will be constant (approximately, but at the cost of determinism).
    
Example:
```js
const {..., physics} = require(`storymode`);
// Create jrender instance:
this.jrender = new physics.JRender({ptsPerMeterFactor:0.5});
this.jrunner = new physics.JRunner(this.engine, this.jrender, this.onRender.bind(this), {fixedTimestep: false});
```

**jrunner.resumeTick()**, **jrunner.pauseTick()**

Controls the ticker that is fired every frame.

Example:
```js
onWillArrive(fromModal){
  super.onWillArrive(fromModal);
  this.jrunner.resumeTick();  
}
onDidExit(fromModal){
  super.onDidExit(fromModal);
  this.jrunner.pauseTick();
}
```

**jrunner.tick()** 

Manually causes the runner to re-render.

**jrunner.dispose()** 

This method needs to be called to clean up references.

Example:
```js
this.jrunner.dispose();
this.jrunner = null;
```

## physics.JWireframeRender Class

A wireframe renderer to be used in development environments.
- Will render bodies, springs, pins and mouse.
- Needs to be added to the `JRunner` list of renders.

Example:
```js
didLoad(ev){
  
  // ... 
  
  this.jrender = ...
  this.jrunner = ...  
  this.mouse = ...
  
  if (true){
    let jwireframeRender =  new physics.JWireframeRender(this.mouse, {lineThickness:1.0, ptsPerMeterFactor: this.jrender.ptm});
    this.addChild(jwireframeRender); // Should be auto disposed on scene dispose
    this.jrunner.renders.push(jwireframeRender); // Attach to runner.render list
  }
  
  this.ready();
  
}
```

### Methods

**constuctor(mouse, callback)**

- *mouse* (Matter.Mouse, optional) `matter.js` mouse instance
- *options* (object, optional) the configuration object.
  - *lineThickness* (float, option, default=3.0) the line style stroke width the wireframe will be drawn with.
  - *ptsPerMeterFactor* (float, optional, default=1.0) adjust the relationship between art points and `matter.js` units. Should be the same as the `JRender` instance value.
  
## physics.jgsap Class Instance 

This class acts as a proxy for `gsap` to animate basic properties of `matter.js` bodies and composites. 

Example:
``` js
physics.jgsap.to(this.box, 2.0, {scale:0.5, x:this.jrender.screenXToPhysMtrs(this.art.ball_3.x),y:this.jrender.screenYToPhysMtrs(this.art.ball_3.y), rotation:180.0, ease:Back.easeInOut, yoyo:true, repeat:-1});
```

### Methods

**from(target, ...)**, **to(target, ...)**, **fromTo(target, ...)** proxies for the `gsap` animation calls, with the same arguments.
- *target* (Matter.body|Matter.composite) `matter.js` body or composite to animate. 
- Supported properties:
  - *x*,*y* coords in `matter.js` coord meters 
  - *rotation* rotation in degrees
    - *_rotationOrigin* (vector, default={x:0.0,y:0.0}) set the rotation origin for the composite animations.
  - *scale* scale in proportion to the starting scale of the `matter.js` body
    - *_scaleOrigin* (vector, default={x:0.0,y:0.0}) set the scale origin for composite animations.
- Note: the values for composite animations are always assumed to be relative 
**killAll()** removes all animations and delayed calls.
**killTweensOf(Matter.body|Matter.composite)** removes all tween information associated with given `matter.js` object.
    