### API

|  Name  |  Signature |       Throws     |
|--------|------------|------------------|
|  keys  | (notation) |[ParseException](https://github.com/zackehh/dot-notes/wiki/Exceptions-and-Parsing-Errors)|

### Description

It may be that you just wish to parse notation for your own purposes (incidentally that was how this library was born). If so, you may make use of the `keys` function in order to parse a String into an Array of keys. These keys will all be Strings **unless** the key represents an Array index, in which case it will be a Number. If your String is invalid, a ParseException will be thrown with some meta information suggesting why the parsing failed.

Parsing is treated under the JavaScript conventions, however please note that your String can start with any type of value (in JavaScript it must be an accessor, e.g. `/^[a-zA-Z_$]+$/`). Below is an example of converting a notation String to an Array of keys.

```javascript
var dots = require('dot-notes');

var keys = dots.keys('this.is["a"].string[\'demonstrating\'].parsing[1]');

// keys == [ 'this', 'is', 'a', 'string', 'demonstrating', 'parsing', 1 ]
```