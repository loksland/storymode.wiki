# store - Local Storage Manager 

This class provides a convenience wrapper around basic local storage support testing, saving and retrieving. 

**This class is not very useful in its current state though is intended to be extended in the future to sync user data to an online store.**

Note values returned will always be strings.

## Properties

- **prefix** (string, default:`jixi`) will be used to prefix local storage variables.
- **enabled** (string, readonly) whether local storage is supported on the current device

## Methods

### store.load(key)

Loads data for key.

- *key* (string) storage identifier 

Returns:
- `value` (string) if key found, otherwise will return `null`

### store.save(key, value)

Saves value for key.

- *key* (string) storage identifier 
- *value* (string) storage data 

Returns:
- `success` (boolean)

### store.remove(key)

Removes storage key.

- *key* (string) storage identifier 

### store.removeAll()

Clears all data for local store.

## Usage Example 

```js
const {..., store} = require(`jixi`);

store.prefix = 'racing'
storage.save('game.highscore', String(this.score))

```