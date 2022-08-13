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