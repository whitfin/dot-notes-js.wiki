*Disclaimer: The previous versions of Dot Notes came with two additional functions; `flatten` and `inflate`. Under the hood, these functions were implemented using the `recurse` function available in 2.x. Due to this, and the less frequent use case of flattening in such a way, `recurse` is now replacing these two functions as the publicly exported option. If you need to recreate `flatten` and `inflate` in your own code, there's a [wiki page](https://github.com/zackehh/dot-notes/wiki/Migration-From-1.x-To-2.x) to show you how.*

### API

|    Name    |          Signature          |
|------------|-----------------------------|
|   recurse  | (object, handler[, prefix]) |

### Description

`recurse` will recursively move through an Object, emitting tuples to a handling functions. The arguments passed to the `handler` function are of `function (key, value, path)`, where `key` is the current key being processed, and `path` is the notation specifying the location of the key. If you wish to have the `path` argument prefixed in any way, you can pass a third parameter to `recurse`, which will be prepended to any paths being emitted.

`recurse` will not look at properties on the Object prototype, as it's mainly designed to work with plain Objects. If you are not planning on using the `path` parameter in your iteration, omit it from your argument list and the generation of this argument will be skipped. This is an optimisation for those who simply which to gain `key/value` pairs.

Below is an example of using `recurse`:

```javascript
var dots = require('dot-notes');

var obj = {
  "this": {
    "is": {
      "my": {
        "path": 5
      }
    }
  }
};

/* Default */

dots.recurse(obj, function (key, value, path) { 
  // this will be called once
  // arguments: [ 'path', 5, 'this.is.my.path' ]
});

/* Performance Optimised */

dots.recurse(obj, function (key, value) { 
  // this will be called once
  // arguments: [ 'path', 5, undefined ]
  // the arguments DO still have length == 3
});

/* Custom Prefix */ 

dots.recurse(obj, function (key, value, path) { 
  // this will be called once
  // arguments: [ 'path', 5, 'test.this.is.my.path' ]
}, 'test');
```