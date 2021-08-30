
# storymode

`storymode` is a layout and transition helper for PixiJS. 

It also provides some utilities for handling sound, physics and user input.

## Methods 

### createApp(htmlEle, fullScreen = false, bgAlpha = 1.0, bgColor = 0x000000, onLoadCallback = null)

Arguments
- *htmlEle* (HTML Element) The element in which to add the Pixi canvas.
- *fullScreen* (boolean) If true will base the canvas dimensions on the window size rather than the containing element.
- *bgAlpha* (float) Opacity of canvas background, between 0.0 and 1.0.
- *onLoadCallback* (function) Function to call after game assets loaded.
- *bgColor* (color) Optional background color of initial canvas.

Example
```js
createApp( document.getElementById('gamediv'), true, 1.0, 0xffffff, ()=>{  
  // Hide loader element
});
```

## Core properties 
- *scaler* (class instance) [Docs](Core-scaler)
- *ui* (class instance) [Docs](Core-ui)
- *nav* (class instance) [Docs](Core-nav) 

## Classes
- *Btn* [Docs](Class-Btn) 
- *Scene* [Docs](Class-Scene) 
- *Camera* [Docs](Class-Camera) 
- *Sprite* [Docs](Class-Sprite) 

## Utilites
- *utils* [Docs](Utils-utils) 
- *Globals* [Docs](Utils-Globals) 
- *Extensions* [Docs](Utils-Extensions) 
- *kb* [Docs](Utils-kb) Keyboard input helper 
- *physics* [Docs](Utils-physics) Handles integration with MatterJS Physics engine 
- *sfx* [Docs](Utils-sfx) Sound effects and music 

