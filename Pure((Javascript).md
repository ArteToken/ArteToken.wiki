This article will explain what is **pure** function in Javascript.

***
## What is a "pure" function?
A pure function doesn’t depend on and doesn’t modify the states of variables out of its scope.

Concretely, that means a pure function **always returns the same result** given **same parameters**. Its execution doesn’t depend on the state of the system.

Pure functions are a pillar of **functional programming**.

## Given an Example
***Non-Pure or Tainted***
```Javascript
var values = {a:1};

function impureFunction(items){
    var b=1;
    items.a = items.a * b + 2;
    return items.a;
}

var c = impureFunction(values);
```