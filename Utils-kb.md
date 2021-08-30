# kb

Keyboard input manager.

## Methods

### kb.onKeyDown(context, listener, ...keys)

Fires callback on key **down** event of provided keys.

- *context* (any) optional context for callback.
- *listener* (function) callback function.
- *keys* (string/integer) keys to listen to. Use string `*` to fire on all key input.
  - Each key can be a char code integer, an individual string character or a string representing a special key (`ENTER`,`SPACE`,`ESC`,`LEFT`,`RIGHT`,`UP`,`DOWN`,`META`,`CNTRL`)

The *listener* function will be sent 3 arguments:
- *key* (string) key represented as a string
- *keyCode* (integer) the key code
- *ev* (event) event object associated with the action

Example:
```js
kb.onKeyUp(this, this.myFn, 'ENTER', 'q', 32);
// ...
listenerFn(key, keyCode, ev){
  if (keyCode == 13){
    // ENTER pressed
  } else if (key == 'SPACE'){
    // SPACE PRESSED
  }
}
```
### kb.onKeyUp(context, listener, ...keys)

Fires callback on key **up** event of provided keys.

### kb.onceKeyDown(context, listener, ...keys)
Same as `onKeyDown(..)` though only fires once.

Example:
```js
// Press any key to continue...
kb.onceKeyDown(this, this.myFn, '*');
```

### kb.onceKeyUp(context, listener, ...keys)
Same as `onKeyUp(...)` though only fires once.

### kb.isDown(key)
Test whether key provided is currently pressed.

- *key* (string/integer) key to test for.
  - Can be a char code integer, an individual string character or a string representing a special key (`ENTER`,`SPACE`, etc.)

### kb.off(context, listener, ...keys)

Unregister listener for both **key up** and **key down** event states. 
- *context* (any) optional context to remove. If only supplied argument then all events registered with the supplied context will be unregistered.
- *listener* (function) optional callback to remove. If supplied without any keys specified (or `*` key) then all key listeners associated with the given listener will be removed.
- *keys* (string/integer) optional keys to remove listeners for. Accepts `*` for all keys. 

Example:
```js
kb.off(this); // Removes all keyboard event listeners for instance
```

### kb.offKeyDown(context, listener, ...keys)

Same as `kb.off(...)` though only targets **key down** events.

### kb.offKeyUp(context, listener, ...keys)

Same as `kb.off(...)` though only targets **key up** events.

