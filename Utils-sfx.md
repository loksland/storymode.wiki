# sfx - Sound Manager Class

Sound Manager Class that uses Pixi Sound. 

**Pixi Sound**
https://pixijs.io/sound/examples/index.html
https://github.com/pixijs/sound

**Requirements**
If no audio assets are queued in the project then this script will not be requested and is not needed.
- `bin/js/pixi-sound.js`
- `bin/js/pixi-sound.js.map` (non production)

**Scene.getSfxResources()** method

Storybook loops through all scenes registered with the **nav** class,
looking for this static method to inform what assets need to be loaded.

Example:
```js
const {sfx} = require(`storymode`);

export default class MyClass extends Scene {
  
    static getSfxResources(){
      
      return {
        ding: 'sfx/ding.mp3',
        dong: 'sfx/dong.mp3'
      };
                        
    }
}
```

The same sound identifier can be queued across multiple scenes as long as the 
associated sound is identical, otherwise an error will be thrown.

## Properties
- **ready** (boolean, readonly) set to `true` when the sound engine and registered audio assets are all loaded and ready to play. User interaction is required to begin loading.
- **sfxEnabled** (boolean) gets / sets whether sound effects are enabled. Default `false`.
- **bgLoopEnabled** (boolean) gets / sets whether background / looping audio is enabled. Default `false`.
- **sfxVolume** (float, range: 0.0 to 1.0, default: 1.0) sound effect volume.
- **bgLoopVolume** (float, range: 0.0 to 1.0, default: 1.0) background volume.
- **volume** (float, range: 0.0 to 1.0, default: 1.0) global volume factor.

## Methods

### sfx.preload(globalResources, callback)

Optionally call this method to queue global audio resources, usually background music.
If this method is not called then it will be called anyway after assets have loaded.
If audio assets are found then the library will load once user has interacted with the document.

- *globalResources* (object) optional global resources to load. 
  Eg `{ding: 'sfx/ding.mp3', dong: 'sfx/dong.mp3'}` 
- *callback* (function) optional callback function after library and resources are loaded.

Example:
```js
// app.js

const {sfx} = require(`storymode`);

createApp(..., ()=>{  
  sfx.preload({mariotheme: 'sfx/mariotheme.mp3'}, ()=>{
    sfx.setBgLoop('mariotheme');    
  });
  // ...
});
```

### sfx.playSFX(resourceID)

Plays requested resource id, queued via `sfx.preload()` or static Scene method `getSfxResources()`

- *resourceID* (string) the identifier for the loaded audio file.

Example:
```js

const {sfx} = require(`storymode`);

export default class MyClass extends Scene {
  
    static getSfxResources(){
      
      return {
        ding: 'sfx/ding.mp3',
        dong: 'sfx/dong.mp3'
      };
                        
    }
    
    // ...
    
    sfx.playSFX('ding');
    
  }
}
```

### sfx.setBgLoop(resourceID)

- *resourceID* (string) the identifier for the loaded audio file.

Sets the resource id to be the looping music track, queued via `sfx.preload()` or static Scene method `getSfxResources()`.
If property **bgLoopEnabled** is `true` then audio will begin playing immediately, otherwise will play as soon as **bgLoopEnabled** is set to true.

### sfx.toggleSfxEnabled()

Toggle sound effect enabled state
  
### sfx.toggleBgLoopEnabled()

Toggle bg music enabled state
  
## Events 

### ready

Called when audio library and audio files are loaded, this is after user interaction with document.

Example:
```js
if (!sfx.ready){
  sfx.on('ready', this.onSfxReady, this)
} else {
  onSfxReady();
}

onSfxReady() {
  sfx.off('ready', this.onSfxReady, this)
}
```

### sfx_enabled_change

Called when sound effects enabled state changes.

### bgloop_enabled_change

Called when bg loop enabled state changes.

