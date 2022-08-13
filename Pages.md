# Page JS

The page JS is encapsulated in a class. Archetype instantiates the class based on the browser's current route.

## The Structure

```javascript
// Home.js

export default class Home {
    // route
    route_ () {
        return "/";
    }

    // libs / components
    use_ ({ helper, homeBanner }) {
    }
}
```

## Reserved Methods

## route_ ()

The route method returns the route that this class is to be instantiated on. 

### In Context

```javascript
route_ () {
    return "/";
}
```

The route can take placeholders for dynamic slugs:


```javascript
route_ () {
    return "/profile/{user}";
}
```

The dynamic slugs can be retrieved too:


```javascript
route_ () {
    return "/profile/{user}";
}

$page () {
    const { user } = this.get("route", "params");
}
```

The method prefixed with a "$" is explained [here](https://github.com/Te5seract/Archetype/wiki/Pages#autoinvoke-).

## use_ ()

The use method is the gateway to all of the libraries and components you wish to use for this page. The use method will also retrieve globally applied libraries and components too.

The use method can do a couple of things. It can merge a library or component into the page instance or just enable you to instantiate them yourself.

### Instantiate

```javascript
// these class instances are lowercase, they're based on the key you provide in the key value pair when initializing Archetype.load();

use_ ({ lib, componentA, helper }) {
   this.lib = new lib();
}
```

### Merge

Merging can take a couple of forms, you can merge specific methods or an entire class into the page. If there are same named methods then the last merged class' method will overwrite the last methods that were merged.

```javascript
use_ ({ lib, componentA, helper }) {
    return [ lib, componentA ];
}
```

### Method Merge

This merges a select few methods into the page class.

```javascript
use_ ({ lib, componentA, helper }) {
    return [
        {scope : lib, methods : [ "methodOne", "methodTwo" ]},
        {scope : componentA, methods : [ "methodA", "methodB", "methodC" ]}
    ];
}
```

## Method Types

## $autoInvoke ()

Any method prefixed with just a "$" will be automatically invoked when the page class is instantiated. 

```javascript
$page () {
    // will be invoked immediately
}
```

## __autoInvoke_decorator ()

Any method prefixed with a "__" will be a decorator. The method name takes two parts:

```javascript __{autoInvokeName}_{decoratorName} () {} ```

### Decorator and AutoInvoke Relationship

Here is a basic example of how the relationship works:

```javascript
__toggleButton_colour () {
    return "red";
}

$toggleButton ({ toggleButtonColour }) {
    const button = document.querySelector("button");

    button.addEventListener("pointerdown", function () {
        if (!this.style) {
            this.style.cssText = `background-color: ${toggleButtonColour};`;
            return;
        }

        this.removeAttribute("style");
    });
}
```

Once the decorator is used in the $toggleButton method the decorator loses all of the "_" characters. An object destructuring is how it can be accessed. In some cases the decorator can be called as a function would as well. 

## Static Methods

Static methods are just standard methods; they're not immediately invoked. 

```javascript
static () {
    // code won't execute unless this method is called
}
```