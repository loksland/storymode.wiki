# scaler

Handles scaling, screen density, resize events and layout.

There are two units used to measure distance information:
- `pixels` are the physical pixels on screen. 
  This unit will be double for a 2x retina screen.
- `points` are screen density independent units, that match CSS units.

**Artboards** represent the PSD (art) document dimensions. 
When a layout is translated from Photoshop to the screen, positions are calculated based on **artboard projections**, set via `configureArtboard()` method.

## Methods  

### configureArtboard(artboardDims, artboardScaleFactor, artboardProjectionParams)
Configures how layouts will be translated to the screen.
- *artboardDims* (object) defines the width and height of all PSD docs, in pts. Eg. `{width:,height}`
- *artboardScaleFactor* (float) The density of the artboard.  
  eg. If the PSD is x2 retina, then this will be set to 2.0
- *artboardProjectionParams* (object) used to create the artboard projections.  
  `default` and `ui` should be present.
  - *alignment* (object,{x:%int%,y:%int%}) -1 (left/top) 0:(centered) 1:(right/bottom) 
  - *scaleFn* (function(stageW,stageH)) will call a function to calculate the scale for the projection. 
  - *scaleToFit* (string) `w` / `h` / `contain` / `cover` (case insensitive). 
  - *matchProjScale* (string) projection slug to match the scale of other projection before applying own limits 
  - *minDensity* (float) limits up scaling. Eg. 1.0 will scale no larger than SD on retina.
  - *pinToProj* (string) projection slug to be used for positioning
  - *minScale* (float) minimum scale. `1.0` will match PSD (accounting for retina).
  - *maxScale* (float) maximum scale. 
  
Example:

```js
const artboardDims = {width: Math.round(756.0*0.5), height:Math.round(1334.0*0.5)}; 
const artboardScaleFactor = 2.0; // How many px in a pt in art
const artboardProjectionParams = {
  default: {
    alignment: {x:0, y:0}, // -1 (left/top) 0:(centered) 1:(right/bottom) 
    scaleToFit: 'contain', // `w` / `h` / `contain` / 'cover' (case insensitive). 
    minDensity: 1.0 // Limits up scaling. Eg. 1.0 will scale no larger than SD on retina. 
  },
  ui: {
    matchProjScale: 'default', // Match the scale of other projection before applying own limits 
    pinToProj: 'default', // Other projection will be used to position 
    minScale: 1, // Lock scale to no smaller than pts match with art.
    maxScale: 1.2 // Avoid oversized UI elements
  }
};
scaler.configureArtboard(artboardDims, artboardScaleFactor, artboardProjectionParams);
```

## Properties 

### scale (alias for scaler.proj.default.scale)
Float values representing `default` projection scale factors.
These properties are used to convert from PSD pts to layout pts.
Eg. 
```js
let tenPt = scaler.scale * 10.0*0.5; // Convert 10px in a retina PSD to screen points
```
### scaleUI (alias for scaler.proj.ui.scale)
Float values representing `ui` projection scale factors.

## Events 

- The scaler will fire resize events when stage dimensions change. 
- The **nav** class will listen for these changes and attempt to reload the current scene/s by calling `shouldReloadOnStageResize(stageW,stageH)` on each.

### resize

Called when stage is resized. The call frequency of method is debounced (throttled).
Note: This call is made *after* `scaler.stageW` and `scaler.stageH` properties have been updated.

Callbacks will receive the following parameters:
- *stageW* (int) the new stage width
- *stageH* (int) the new stage height

Usage:
```js

scaler.on('resize', onStageResize);

function onStageResize(stageW, stageH){
  
  // ...
  
}

```

Cancel event listener:
```js
scaler.off('resize', onStageResize);
```

### resize_immediate

Called when stage is resized, though the call is not debounced.  
Note: This call is made *before* `scaler.stageW` and `scaler.stageH` properties have been updated.

Callbacks will receive the following parameters:
- *stageW* (int) the new stage width
- *stageH* (int) the new stage height

Usage:
```js

scaler.on('resize_immediate', onStageResize);

function onStageResizeImmediate(stageW, stageH){
  
  // ...
  
}

```

## Fullscreen 

- The scaler handles fullscreen mode using the `fscreen` library.
- Full browser resizing is also supported for browsers that don't support fullscreen (only in apps in non-fullscreen mode).
- A `fullscreen` class is added to the app containing div that can be styled to support full browser mode.

### toggleFullScreen(ele = null, forceState = null)

Switches between normal and fullscreen.
- *ele* (HTML Element, optional) Optionally set the HTML element that will be resized to full screen.
  - If not set then the `<html>` element will be used.  
  - Full browser resizing ignores this property
- *forceState* (boolean, optional) Force the fullscreen state instead of toggling.

### isFullScreen()

Returns: (boolean) if the app is full screen (or full browser).

### Event: `fullscreenchange`

Fires when the app changes fullscreen (or full browser) state. 

Usage:
```js
scaler.on('fullscreenchange', this.syncState, this); // 3rd arg is function scope

dispose(){
  scaler.off('fullscreenchange', this.syncState, this);
  // ...
}
```




