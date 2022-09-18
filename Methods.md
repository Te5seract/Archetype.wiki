# Scoped Methods

## get(...dir)

This method comes out of the box for all page classes. If you provide a list of arguments to an internal property for this class it will get the value, eg:

Let's say the page class structure looks like this in the dev tools (console.log(this);):

```
Home {}
    [[Prototype]]: Object
    route : {route : "/", path : "/", params : {...}}
```

You want to get the route params:

```javascript
this.get("route", "path"); // returns "/"
```

## instantiate([])

The instantiate method instantiates classes to be instantiated on all pages and will be bound to those instantiated pages.

```javascript
this.instantiate([GlobalScript]);
```

The only param it takes is an array of classes that it will instantiate and bind.

This method must come before the load or use method, eg:

```javascript
new Archetype(function () {
    this.instantiate([GlobalScript]);

    this.use([])
        .load([]);
});
```