__Equations__ is a [mathjs](http://mathjs.org) extension for working with
a collection of named expressions. Optimized for computation performance, the __Equations__ class
computes derivatives quickly and lets you compile() a Javascript function that evaluates
all of the expressions for a given scope.

### Usage
Create a Javscript __line()__ function that evaluates and updates a scope object:
```JS
var eq = new Equations();
eq.set("y", "slope*x + intercept");
var line = eq.compile();
var scope = {
    x:2, 
    slope:3, 
    intercept:10
};
line(scope).y.should.equal(16);
```
Find the derivative expression of __y__:

```JS
eq.derivative("y","x").should.equal("y_dx");
var dy = eq.get("y_dx");
dy.should.equal("slope");


