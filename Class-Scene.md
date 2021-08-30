
### Scene class 

The scene class represents a distinct screen in the application. 

Scenes are loaded and displayed by the `nav`, and are closely coupled to this class.

## Initiation methods 

### constructor(sceneData, psdID = null, bgColor = 0x000000, createCamera = false)
Called when class instance is created, before being added to stage.

- *sceneData* (object) any data passed to the scene.
- *psdID* (string) the name of the Photoshop document primarily associated with this scene, including extension. Eg. `mylayout.psd`
- *bgColor* (uint) the color, as a hex int to be used in the background. Eg. `0xff3300`
- *createCamera* (boolean) whether a camera will be needed

Subclass example:
```js
constructor(sceneData){
  
  super(sceneData, 'template.psd', 0x000000, false); 
  
}
```

### didLoad(event)

Called after class is added to stage. 
- *event* (event) to be passed to the super 

Note: `this.ready()` needs to be called before new scene is brought on.

Subclass example:
```js
didLoad(ev){
  
  super.didLoad(ev)
  
  // Add artwork here
  
  this.addArt();
  
  this.ready(); 
  
}
```


## Lifecycle methods

Example:
```js
onWillArrive(fromModal){
  
  super.onWillArrive(fromModal);
  
  // Perform pre enter transition operations
  
}

onDidArrive(fromModal){

  super.onDidArrive(fromModal);
  
  // Perform post enter transition operations
      
}

onWillExit(fromModal){
  
  super.onWillExit(fromModal);
  
  // Perform pre exit transition operations
  
}

onDidExit(fromModal){
  
  super.onDidExit(fromModal);
  
  // Perform post exit transition operations
  
}

dispose(){
  
  // Perform clean up before instance is destroyed  
  // Call super method *after* clean up. 
  
  super.dispose();
  
}
```

## Resize methods 

### shouldReloadOnStageResize(stageW, stageH) 

Override this method and return `false` to prevent the *nav* from automatically reloading the scene 
when a stage resize is detected. 

Usage:
```js
shouldReloadOnStageResize(stageW, stageH){
  
  // Do something with new dimensions (also available via scaler.stageW, scaler.stageH)
  
  return false; // Cancel automatic reload
  
}
```

## Transition methods 

`mario` transition specific configuration:
```js
getMarioTransPt(forArrive){
  return new Point(stageW*0.5, stageH*0.5);
}

// Return 0.0 for none
getMarioTransFocusRad(forArrive){
  return 100.0;
}
```

## Properties 

### sceneData (object)
Any data passed to the scene on creation

### psdID (string)
The full name of the associated Photoshop document. `ui.addArt()` uses this property to find textures.

### name (string)
Unique name of this scene instance. 

### bgColor (uint)
Background color 

### camera (Camera)
Camera instance (if added).


