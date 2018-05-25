This article will explain what is **pure** function in Javascript.

***
## What is a "pure" function?
* A pure function doesn’t depend on and doesn’t modify the states of variables out of its scope.

* Concretely, that means a pure function **always returns the same result** given **same parameters**. 

* Its execution doesn’t depend on the **state/data/changes** of outside system.

* **NO SIDEEFFECT**

Pure functions are a pillar of **functional programming**.

## Side Effect
Side effects include, but are not limited to:
* Making a HTTP request
* Mutating data
* Printing to a screen or console
* DOM Query/Manipulation
* Math.random()
* Getting the current time

## Given an Example
**Pure Javascript Funtction**
```Javascript
function AftrTax(Price) {
 return (Price * 0.20) + Price;
}

```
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