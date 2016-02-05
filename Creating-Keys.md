### API

|  Name  |         Signature         |
|--------|---------------------------|
| create | (object, path[, value]) |

### Description

Dot Notes allows you the ability to create a potentially nested key inside an Object with very little effort using the `create` function. This function accepts a path of dot/bracket notation, an optional value, and an optional target object. If no value is provided, naturally `undefined` will be used. If no target is provided, a logical container will be selected and populated, before being returned.

This function is mutable in that it will modify the target passed in. It will also clobber any previous values you have set if you set the same path twice (i.e. it will overwrite values). 

Below is an example of creating a nested path inside an Object container.

```javascript
var dots = require('dot-notes');

/* Objects */

var obj = dots.create(null, 'this.is["my"].array[0]', 5);

// obj  == { "this": { "is": { "my": { "array": [ 5 ] } } } }

var obj2 = dots.create(obj, 'this.is["my"].array[1]', 10);

// obj  == { "this": { "is": { "my": { "array": [ 5, 10 ] } } } }
// obj2 == { "this": { "is": { "my": { "array": [ 5, 10 ] } } } }

/* Arrays */
var arr = dots.create(null, '[0].value', 5);

// arr  == [ { "value": 5 } ]

var arr2 = dots.create(arr, '[1].value', 10);

// arr  == [ { "value": 5 }, { "value": 10 } ]
// arr2 == [ { "value": 5 }, { "value": 10 } ]
```