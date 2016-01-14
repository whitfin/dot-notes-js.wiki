For the most part, 2.x is compatible with 1.x, and any behaviour changes you see are simply results of bugs in the 1.x branch (of which there are plenty). There is one major change though, which warranted the major bump: 

With the new 2.x version of Dot Notes, the `flatten` and `inflate` functions have been removed, in favour of using `recurse`. Since this is a breaking change, you'll have to implement it yourselves if you wish to keep using this functionality. In the interest of being helpful, below are examples of how you can implement the same behaviour using `recurse`.

These examples are lifted from the 1.x version of Dot Notes. Implement your own Error checking as you like.

### Flatten

```javascript
var dots = require('dot-notes');

function flatten(obj){
  var notatedObj = { };

  dots.recurse(obj, function(value, key, path){
    notatedObj[path] = value;
  });

  return notatedObj;
}
```

### Inflate

```javascript
var dots = require('dot-notes');

function inflate(flattened, target){
  var flattened = target || { };

  Object.keys(flattened).forEach(function(k){
    dots.create(k, flattened[k], unNotatedObj);
  });

  return flattened;
}
```