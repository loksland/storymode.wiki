# physics - Physics Utility

Handles translation between matter.js and Pixi coord space.

**matter.js**
https://brm.io/matter-js/

**Requirements**
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/matter-js/0.17.1/matter.min.js" integrity="sha512-3CP+e7z5ieYYTIyvRvV3eGVYR67yXg5V2mWfg8pEJJd2mlh8tG/cnDv5scTmRztEYHTksBlpPOmxFOiMtHfZdQ==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

## physics.JRender Class

- Is the primary class for handling translation of `matter.js` coord space to Pixi coord space.
- Manages inter positional syncing of display object & physics body pairs via `JLink` class instances
- It is handed to the `JRunner` instance for queuing rendering

### Properties 

**jrender.mouseElement** Returns the appropriate HMTL element to supply to the constuctor of the `matter.js` Mouse.

Example:
```js
this.mouse = Mouse.create(this.jrender.mouseElement);
```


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

**jrender.addRect(displayObject, options)** 

Creates a `matter.js` rect physics body based on supplied display object.

- *displayObject* (displayObject) any art defined Container or Sprite instance.
  - Supplied display objects must have unique names or an error will be thrown
  - Only display objects with center registration are supported
- *options* (object, options) `matter.js` body options. Eg. `friction`, `restitution` etc.
  - Property reference: https://brm.io/matter-js/docs/classes/Body.html#properties

Returns:
- *body* (Matter.Body) matter.js body object instance that was created.

**jrender.addCircle(displayObject, options)** 

Same as `addRect()` method though creates a circle physics body.

**jrender.linkFor(ref)** 

Returns the `JLink` associated for the supplied reference.

- *ref* (multiple) can be a string of the display object name or `matter.js` physics body label, a `matter.js` physics body instance or a PIXI display object.
  
Returns:
- *jlink* link instance if found, otherwise will return `null`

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

## physics.JLink Class

Created and stored in the `JRender` Class. Represents a relationship between a display object and a `matter.js` physics body. 

Example:
```js 
this.jrender.linkFor('ball_0').autoSync = false;
this.jrender.linkFor('ball_0').body.isStatic = true;
this.art.ball_0.x = 100.0;
this.jrender.linkFor('ball_0').syncToDispo();
````

### Properties 
- **autoSync** (boolean, default true) whether the runner will update the  
  display object to match to the `matter.js` physics body every frame.
- **syncProps** (object) allows custom control over what properties are synced.
  - `x` (boolean, default=true)
  - `y` (boolean, default=true)
  - `rotation` (boolean, default=true)
- **body** the associated `matter.js` physics body. 
- **dispo** the associated Pixi display object.
  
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

**jrender.constructor(engine,jrender,onRender,options)** 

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

**jrender.resumeTick()**, **jrender.pauseTick()**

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

**jrender.tick()** 

Manually causes the runner to re-render.

**jrender.dispose()** 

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

## Methods

### constuctor(mouse, callback)

- *mouse* (Matter.Mouse, optional) `matter.js` mouse instance
- *options* (object, optional) the configuration object.
  - *lineThickness* (float, option, default=3.0) the line style stroke width the wireframe will be drawn with.
  - *ptsPerMeterFactor* (float, optional, default=1.0) adjust the relationship between art points and `matter.js` units. Should be the same as the `JRender` instance value.

