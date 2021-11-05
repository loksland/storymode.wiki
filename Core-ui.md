# ui

Projection and scale aware convenience extensions of Pixi display object classes. Relies on exported PSD data.

## Methods

### ui.registerPsdInfo(psdData)

Pass the exported PSD JSON data to the `ui` class.

Example:
```js 
ui.registerPsdInfo(utils.requireAll(require.context('./ui', false, /.json$/)))
```

### %display_obj_class%.fromTx(txPath)

Loads supplied texture to target class automatically scaled and positioned based on the projection properties of the `scaler` class.

- *txPath* (string) a reference to the containing PSD document and name, separated by a fwd slash.

*Returns*

- *added* (DisplayObject) Display object instance

Example:
```js
const ico = Sprite.fromTx('home.psd/icon'); 
```

Supported display objects:
- *Sprite* - `layer` in PSD. (`.img` is assumed)
  - Use `layer.div(white)` for a Sprite with the built in *PIXI.Texture.White*
  - Use `layer.div(empty)` for a Sprite with the built in *PIXI.Texture.Empty*
  - Use `layer.div(clone:other_layer)` for a Sprite with another Sprite's texture  
- *Container* - `layer.div` in PSD.
- *Text* - `layer.tf` in PSD. 
- *Btn* - `layer.btn` in PSD. 
- *Graphics* - `layer.rect` in PSD. 

### AnimatedSprite.fromTx(txPath)

Optionally load an animation registered in associated spritesheet with given basename (no trailing '_[0-9]+').

- The texture info / layout from the first frame will be used. 
- Ensure `auto-detect animations` is enabled in the Texture Packer file settings. Note that `ui.addArt()` will not detect animations.

### ui.addArt(txNameGlobA, txNameGlobB, ...)

Will add all matching textures to the calling instance according to nesting, scale and position settings in the PSD export data and `scaler` class.

This method is usually called by a `scene` (or `camera`) and will load textures found in the PSD associated with the scene via the `psdID` property.

Nested display objects (display objects within display objects) are automatically added as well.

- **txNameGlob arguments** (string) optional textures to include / exclude.  
  Accepts wildcard filtering Eg. `*_tx_suffix`, `!tf_match*`, `tx_prefix_*`

Returns:

- *added* (array) An array of display objects added to the calling instance.
- All display objects added will also be appended to a property called `art` of the calling instance, in a lookup object by texture name.

Example: 
```js
didLoad(ev){
  
  super.didLoad(ev)
  
  const added = this.addArt('!healthbar', 'player_*', '!mountains*');
  
  const head = this.art.player_head; // Access added display object
  
  // ...
  
}
```

### ui.getArt(txNameGlobA, txNameGlobB, ...)

Will return an array of texture names that match the supplied globs.

### registerFonts(fontConfig)

Optionally configure webfonts to be used within the app. Google Fonts is the only supported webfont provider.

This method is optional, if the font family is not configured the platform will attempt to automatically 
load the Google Fonts referenced in the PSDs. This assumes the font name is identical between Google Fonts and the Photoshop output.

Font styles will be loaded automatically based on those defined in the PSDs and optional *additionalStyles* properties.

- *className* (string) A unique name to reference the font, eg `heading`, `serif`, `button` etc.
  - *psdFontNames* (array) A list of PSD font names to target. (eg. `Montserrat`)
  - *googleFontName* (string) The corresponding Google Font name. (eg. `Montserrat`)
  - *additionalStyles* (array) Any additional styles to load in the format as outputted in PSD data. Eg. `['bold italic','thin','italic','900','900 italic']`. This is not usually required as the platform will load all styles referenced in the PSD data.
  - *fallbacks* (array) A list of fallback fonts to be queued. Eg. `['sans-serif']`

Example:
```
ui.registerFonts({
  standard: {psdFontNames: ['Montserrat'], googleFontName: 'Montserrat', additionalStyles:['bold italic','thin','italic'], fallbacks:['sans-serif']}
});
```

### regiserSpritesheetPath(path)

Optionally set path to spritesheet files (`.tps`), include trailing slash. Default is `img/`. 
 