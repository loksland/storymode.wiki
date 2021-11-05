# sfx - Sound Manager Class

Sound Manager Class that uses Pixi Sound. 

**Pixi Sound**
https://pixijs.io/sound/examples/index.html
https://github.com/pixijs/sound

**Requirements**
If no audio assets are queued in the project then this script will not be requested and is not needed.
If the PIXI Sound script is not already loaded by the HTML, it will be loaded on first user interaction with the document from the following file paths: 
- `(build0)/js/pixi-sound.js`
- `(build)/js/pixi-sound.js.map`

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
- **sfxready** (boolean, readonly) set to `true` when the sound engine and registered audio assets are all loaded and ready to play. This will be set to true before background audio assets are loaded.
- **bgready** (boolean, readonly) set to `true` when the background audio assets queued by `sfx.enqueueBgResources()` are loaded.
- **sfxEnabled** (boolean) gets / sets whether sound effects are enabled. Default `false`.
- **bgLoopEnabled** (boolean) gets / sets whether background / looping audio is enabled. Default `false`.
- **sfxVolume** (float, range: 0.0 to 1.0, default: 1.0) sound effect volume.
- **bgLoopVolume** (float, range: 0.0 to 1.0, default: 1.0) background volume.
- **volume** (float, range: 0.0 to 1.0, default: 1.0) global volume factor.
- **waitForInteractionToLoad** (boolean, default=true) If `false` then will load immediately when able, rather than waiting for user to interact with the DOM. Should be called before or during `storymode.createApp()` callback.

## Methods

### sfx.enqueueBgResources(bgResources)

Optionally call this method to queue global background audio resources.
- These assets will be loaded after all other assets are loaded and ready to use.
- Should be called before or during `storymode.createApp()` callback.

- *bgResources* (object) optional global resources to load. 
  Eg `{ding: 'sfx/ding.mp3', dong: 'sfx/dong.mp3'}` 

Example:
```js
// app.js

sfx.waitForInteractionToLoad = false;
sfx.setBgLoop('cello'); // Will be played when ready
sfx.enqueueBgResources({cello: 'audio/cello.mp3'}); 

createApp(...)
```

### sfx.playSFX(resourceID, options)

Plays requested resource id, queued via `sfx.preload()` or static Scene method `getSfxResources()`

- *resourceID* (string) the identifier for the loaded audio file.
- *options* (object, optional)
  - *pan* (float, -1.0 to 1.0) set the pan for playback.
  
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

Sets the resource id to be the looping music track, queued via `sfx.setBgLoop()`.

### sfx.toggleSfxEnabled()

Toggle sound effect enabled state
  
### sfx.toggleBgLoopEnabled()

Toggle bg music enabled state
  
## Events 

### sfxready

Called when audio library and audio files are loaded, though background files may still be downloading.

Example:
```js
if (!sfx.sfxready){
  sfx.on('sfxready', this.onSfxReady, this)
} else {
  onSfxReady();
}

onSfxReady() {
  sfx.off('sfxready', this.onSfxReady, this)
}
```
### bgready

Called when background audio files are loaded, this will be after all other audio files queued by scenes.

Example:
```js
if (!sfx.bgready){
  sfx.on('bgready', this.onBgReady, this)
} else {
  onBgReady();
}

onBgReady() {
  sfx.off('bgready', this.onBgReady, this)
}
```

### sfx_enabled_change

Called when sound effects enabled state changes.

### bgloop_enabled_change

Called when bg loop enabled state changes.

