### API

|  Name  |    Signature   |       Throws     |
|--------|----------------|------------------|
|   get  | (path, object) |[ParseException](https://github.com/zackehh/dot-notes/wiki/Exceptions-and-Parsing-Errors)|

### Description

Just like the creation of keys, Dot Notes allows for simple value retrieving on a potentially nested path.
The `get` function takes a String argument in the form of a path of dot/bracket notation, and the Object to pull your value out of. If no value is found, undefined will be returned. Please note that `get` will continue to follow your path even if it hits a dead-end. For example, if you specify `"my.path"` and `my` is a Number, you will get the value of `my.path` (`undefined`), rather than `my`. All parsing of the path is done using the [keys](https://github.com/zackehh/dot-notes/wiki/Parsing-Notation-Strings) function.

Below is an example of retrieving a nested path inside an Object container.

```javascript
var dots = require('dot-notes');

/* Objects */

var val = dots.get('this.is.my.path', {
  "this": {
    "is": {
      "my": {
        "path": 5
      }
    }
  }
});

// val == 5

/* Arrays */
var val2 = dots.get('[0].value', [ { "value": 5 } ]);

// val2 == 5
```