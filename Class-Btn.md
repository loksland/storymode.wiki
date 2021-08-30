# Btn class

The globally defined `Btn` class extends `PIXI.Graphics` and contains a `Pixi.Text` field for the label.

## Properties

### text (string) 
The text label contents. The button will automatically adjust its width to fit the new contents. The text field alignment (`tfParams.align`) informs how the new size will expand.

### isMultiline (boolean, read only) 
Informs whether the label has line breaks.

### setBtnTintOn (hex color)
All sprite buttons / sprite children will have a tint applied to them during down state. Use `0xffffff` for no tint.

## Methods

### registerClass(className, btnClassDefinition)
Registers a styling class definition.

Example:
```js
Btn.registerClass('red', { 
  gfxParams: {
    line: {
      width: 0,
      color: 0x0000ff,
      alpha: 1.0,
      alignment: 0
    },
    fill: {
      color: 0xff3300,
      alpha: 1.0
    },
    bevel: 5.0
  },
  tfParams: {
    color: 0x000000
  }
});
```

- - -

## Click events 
Buttons will automatically fire their parent's `onBtn()` method if it is defined.

Usage:
```js
// Scene

onBtn(btn){ // Overwrite scene method

  if (btn.name == 'my_btn'){
    // Perform action
  }
  
}
```

## Photoshop setup 

Create a layer group with `.btn` prefix, eg. `btn_2.btn(ui,hug:tr)`.
- The first text field found within will be used for `tfParams`. The button style may overwrite some of these properties.
- Labels are always rendered in the center of the button. The alignment of the text field will define how the button will resize horizontally around it's text dimensions.
- The dimensions of the button will be used for the graphic background of the button. The button style will define the other properties.

## Making a button from any display object

Any sprite or container can be converted to a button by using the global `makeBtn` method.
- Optionally pass a click callback. If none is set the button parent's `onBtn` method will be used (if defined).

```js 
// Scene

didLoad(ev){
  
  ...

  this.art.my_sprite.makeBtn(this.onMyBtn.bind(this));
  
  ...
  
}

onMyBtn(btn){ 

  // Perform action
  
}

```

## Styling

The class property can be used to define how to style a given button.

- The `default` button style will be used by default and must exist in the config.
- Set a PSD property called `class` to use a custom class.
The `class` can also be defined in the scene before adding art:

```js
// Scene 

constructor(sceneData){
  
  super(...); 
  
  // Map textures to any dynamic content
  this.mapTxInfo({
    'my_btn.class' : 'feature' // Custom button style
  });
  
}

```






