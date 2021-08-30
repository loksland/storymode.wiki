# Camera  

The camera is a `PIXI.Container` set up for panning around a visual scene that extends beyond the stage.
- The camera's dimensions match the stage dimensions.
- The camera's x & y origin point is the top left corner of the stage.

### Adding the camera 

Request a camera for your scene with in the constructor argument. 
- The camera can then be accessed with `this.camera`.

Example:
```js
// Scene 

export default class MyScene extends Scene {
    
    constructor(sceneData){
      
      const addCamera = true;
      
      super(sceneData, 'myscene.psd', content.colors.playBgCol, addCamera); 
      
      this.camera.maxVisibleY = stageH;
      
      // ...
      
    }
    
}

```

### Camera.maxVisibleX, Camera.minVisibleX, Camera.maxVisibleY, Camera.minVisibleY : *Number*

Limits the visible range the camera can pan.
- Eg. Setting `this.camera.maxVisibleY = stageH;` will not allow the camera to pan its bottom edge below the bottom of the stage.
- Set to `false` to remove limit, this is the default value.

### Camera.hardLimitVisibleBounds : *Boolean* 

- If set to `true` the camera will never venture out of its visible bounds (if any).
- If set to `false` the camera will try to keep within visible limits though may go over occasionally and briefly to preserve smooth movement.

### Camera.track(trackee, jump)

Tells the camera to pan so that the `trackee` clip (or point) is centred in its view.

- If the trackee is moving the camera will aggressively move to keep the subject in the shot. 
- If the trackee is stationary the pan will be softer and slower.

Arguments:
- `trackee` (PIXI.DisplayObject) The display object target to track, needs to be a child of camera (or child of child etc.) Set to *null* to stop tracking. 
- `jump` (Boolean, optional, default:false) If set to `true` the camera will jump to the trackee's position rather than animating into position.

### Camera.registerParallaxItem(dispo, factorX, factorY, loopX, loopY) 

Register child of the camera to move relative to the camera, giving the illusion of depth.

Arguments 
- `dispo` (PIXI.DisplayObect) The display object to move 
- `factorX` (Number) How far to move the subject relative to the camera horizontally.
  - `1.0` = Locked to the camera, infinitely far away, like a HUD element or a distant star. 
  - `0.8` = Distant clouds 
  - `0.7` = Distant mountains 
  - `0.5` and below = Close to camera 
  - `Under 0.0` = Moves inverse to camera, good for very close items in foreground
- `factorY` (Number, optional) How far to move the subject relative to the camera vertically. If set to `null` or omitted then `factorX` will be used. 
- `loopX` (Boolean, optional, default:false) If `true` will reposition the clip to reappear when it is panned off stage horizontally. Clip can have any reg position.
- `loopY` (Boolean, optional, default:false) If `true` will reposition the clip to reappear when it is panned off stage vertically. If set to `null` or omitted will take the same value as `loopX`. Clip can have any reg position.

### Camera.adjustParallaxItemHeightToCoverVisBtm(dispo)

Will adjust subject's height to at least cover to meet bottom of camera's visible range. Assumes clip has a vertical registration at the top (0.0). 

Arguments 
- `dispo` (PIXI.DisplayObect) The display object
