Let's take a quick look at the entry point class' methods first.

## watch(instance, ...instances)

This function typically takes one parameter, this function will watch the class instance is passed into this it, and gather information on it to pass to the various services and providers within the abstraction of Archetype.

This function only varies when using the pages() Archetype method. Examples of this particular function will be showcased below.

**Parameters**

instance: {object} (required) an non-instantiated class instance.

...instances: {object} (optional) an array of non-instantiated (only used for the page method at this time)

---
## set(name, json)

The set method is only used for the env() method in the entry point file.

**Parameters**

name: {string} (required) the name of this particular environment variable.

json: {object} (optional) the JSON object to set as an environment variable value.

---
## pages

This method is the crux of what Archetype is all about, pages are an important part of JavaScript, the point of this framework is to scope certain JS to a page scope. 

**Context:**

```javascript
import Archetype from "@te5seract/archetype";

// pages
import Home from "./Home.js";

// components
import Home from "./Services.js";
import Home from "./Banner.js";

class Main extends Archetype {
    pages (watch) {
        watch(Home, Services, Banner);
    }
}
```

Above, the watch method has three arguments. The last two arguments are components, they will end up being attached to the first class in the list of parameters.

---

## constants(watch)

This method will provide the watch method from within the method itself.

**Context:**

```javascript
import Archetype from "@te5seract/archetype";

// constants
import Observer from "./Observer.js";

class Main extends Archetype {
    constants (watch) {
        watch(Observer);
    }
}
```

---

## globals(watch)

This method will set global classes to the Archetype object. These classes will always be accessible.

```javascript
import Archetype from "@te5seract/archetype";

// globals
import Helper from "./Helper.js";

class Main extends Archetype {
    globals (watch) {
        watch(Helper);
    }
}
```

---
## env(set)

The env method allows you to set environment variables via a JSON file that will be accessible pre-evaluation time, this is only used in the page classes for the time being. Let's have a look at how this is used.

**Context:**

First, let's take a look at our environment json:
```json
{
    "edit_route" : "/_edit"
}
```

Next let's set up the environment identifier:
```javascript
// Main.js
import env from "./env/config.json" assert { type : "json" };

class Main extends Archetype {
    env (set) {
        set("config", env);
    }
}
```

Then, from within a page class, we can get this and in this instance, if we want to have dynamic routing, we can access it from the config_ of a page class:

```javascript
export default class Editor {
    config_ () {
        const { edit_route } = this.env("config");

        return {
            route : [ `${ edit_route }/{userid}/{pageid}` ]
        };
    }
}
```
---

## $method()

Any method prefixed with a single `$` will act like an IIFE. There can be as many of these methods as needed