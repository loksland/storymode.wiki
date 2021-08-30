# nav

Handles scene transitions and modal display.

## Methods

### setScenes(scenes)
Registers scenes to be loaded.
- *scenes* (object)
  
Example:
```js
const scenes = {
  home: {class: Home, sceneData: {}, default:true}, //, default:true
  play: {class: Play, sceneData: {}}
}
nav.setScenes(scenes);
```

### openScene(sceneID, isModal = false, transID = 'fade', sceneData = null)
Attempts to load a given scene by its id.
- *sceneID* (string) Unique id for the scene as supplied to `setScenes()`
- *isModal* (boolean) If true will load the scene over existing scene without disposing it. Use `nav.dismissScene()` to remove the new scene. 
- *transID* (string) the transition identifier to use.
- *sceneData* (object) simple object to be merged with the inherent scene data.

Example:
```js
nav.openScene('play', true, 'pan:down')
```

### dismissScene()
Will dismiss current modally presented scene.

## Transitions

- `fade`
  Simple fade in effect.
- `over`
  This transition is designed for scenes displayed modally. The background scene will be blurred.
- `pan` 
  Pan in any direction. Set the *camera* direction using colon separator: 
  Eg.`pan:up`,`pan:down`,`pan:left`,`pan:right`.
- `parallax` 
  Same as `pan` though elements will move relative to their `z` properties (defined in PSD).
- `mario`
  Will close in a telescope/spot light effect as seen in early Mario games.
  Optionally supply the background fill color using colon separator: `mario:ff3300`.  
  Use `nav.trans.mario.setDefaultBgCol(0xff3300)` to set globally.
  Location and size of incoming and outgoing spot light is set using incoming and outgoing scene methods `getMarioTransFocusRad():%float%`, `getMarioTransPt(%isIncoming%):%point%`
- `pixelate` 
  Will use a blocky pixel transition reminiscent of early Mario games.
  
## Notes

- A modally presented scene can be replaced with a non-modal scene then dismissed to return to original scene.
- A modal can be presented over an existing modal.


