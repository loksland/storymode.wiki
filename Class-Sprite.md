
# Sprites

Sprites can be created based on PSD art that support multiple sub display objects and complex functionality.

- Sprites can be extended from `PIXI.Sprite` or `PIXI.Container`

- The `init()` method is called automatically when the sprite is loaded from the  `.fromTx()` method, and is called after PSD projection is applied

## Simple Sprite 

Class definition:
```js
export default class Healthbar extends PIXI.Sprite {
  
  constructor(tx){   
    super(tx);
  }
  
  init(){ // Called after PSD projection is applied
    this.dims = new Rectangle(0.0,0.0,this.width*(1.0/this.scale.x),this.height*(1.0/this.scale.y))
    this.barFill = new Graphics();
    this.addChild(this.barFill);
    this.setHealth(100, false); 
  }
  
  setHealth(healthPerc, animate = true) {
    // ...
  }
  
}
```

Scene:
```js
let healthbar = Healthbar.fromTx(this.psdID + '/' + 'healthbar');
this.addChild(healthbar);
// ..
healthbar.setHealth(50);
```

## Container Sprite 

Class definition:
```js
export default class Archer extends PIXI.Container {
  
  constructor(){   
    super();
    this.health = 100
  }
  
  // Called after PSD projection is applied
  init(){
    
    this.bowLine = new Graphics();
    this.addChildAt(this.bowLine, this.getChildIndex(this.art.hand_pull)-1);    
    this.bowRestingScale = this.art.bow.scale.clone();
    
    // ...
    
  }
  
  // Custom method
  setup(isPlayer, facingLeft){
    // ...
    this.on('removed',  this.dispose);
  }
  
  // Properties:
  
  set healthbar(healthbar) {
    
    this._healthbar = healthbar;
    this._healthbar.setHealth(this._health, false);
    
  }
  
  get health(){
    
    return this._health
    
  }
  
  set health($health){
    
    this._health = $health
    
    if (this._healthbar){
      this._healthbar.setHealth(this._health, true);
    }
    
  }
  
  // Clean up 
  // --------
  
  dispose(){
      
    this.off('removed',  this.dispose);
    this._healthbar = null;
    
  }
  
  
}
```

Scene:
```js
let archer = Archer.fromTx(this.psdID + '/' + 'player'); // Will automatically add children textures as child sprites.
archer.setup(true, false); // Manual custom setup
this.camera.addChild(archer);
this.archers.push(archer);
```

### Registering a class for a texture name.

Global class for texture:

`app.js`:
```js
const {..., ui} = require(`storymode`);
// ...
import MusicBtn from './sprites/musicBtn.js';
ui.registerClassForTx(MusicBtn, '*/music_btn');
```

Scene specific:

`MyScene.js`:
```js

const {..., ui} = require(`storymode`);
import MusicBtn from './sprites/musicBtn.js';

export default class Home extends Scene {
    
  constructor(sceneData){
    
    super(sceneData, 'home.psd', 0x012f49); 
    ui.registerClassForTx(MusicBtn, this.psdID + '/music_btn');
    
  }
  
  didLoad(ev){
    
    super.didLoad(ev)
    
    this.addArt();
    
  }

}


```




