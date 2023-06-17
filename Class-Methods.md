Within each class instantiated by the Archetype framework, there are important methods. 

## config_()

This method is quite an important one, it will in some cases be required, mainly for the page classes. It will set up the dependencies and such for the current class and to some degree even define it.

**Context**

```javascript
export default class Home {
    config_ () {
        return {
            name : "home",
            route : [ "/home", "/", "/index" ]
        };
    }
}
```
### env(name)

The config method can access set environment variables, this only works for page classes at the moment. Environment variables can be accessed before the page class has even been instantiated, allowing for much more dynamic capabilities for routing.

**Context:**

```javascript
config_ () {
   const { dynamic_slug } = this.env("config");

   return {
       name : "page",
       route : [ `${ dynamic_slug }/page` ]
   };
}
```
---

The config method returns an object from within it, some of the properties that this method returns are the following:

---
### name : _string_

The name sets a custom name to the class, avoid using "/" anywhere in the name. If no name is provided, then the class' name will be used.

---
### route : _array_

This property is for page classes, the route will look at the current URL and compare the route(s) passed into this property, and select which JS page to load based on this information.

---
### use : _array_

This property can take whatever global or constant classes have been defined in the entry point file and bring them into the scope of whatever class' config has asked to use these classes. Once it has become part of the class it has been called into, it must be instantiated with the _new_ keyword.

When anything is _used_ or _required_ or _merged_ these classes can only be namespaced to become a part of what ever class wants to use these other classes, for example:

```javascript 
config_ () {
    return {
        use : [
            "globals/helper",
            "constants/observer"
        ]
    };
}

$start () {
    const helper = new helper();
}
```
---

### require : _array_

The require property is a lot like use; however, the _new_ keyword does not have to be used when instantiating anything that has been required in, much like the use property.

**Context**

```javascript
config_ () {
    return {
        require : [
            "globals/helper",
            "constants/observer"
        ]
    };
}

$start () {
    this.helper.method();
}
```
---

### merge : _array_

This property can become quite complex, it can behave like the other two, _use_ and _require_. 

**Context**

Simple use, in which the entirety of another class get merged into the one it is called into:

```javascript
merge : [
    "constant/observer"
]
```

Every method from observer will be merged into the class it was called in. What if the class it was called into already has the same method names? Well, in this case, they will be overwritten.

To avoid this, the property has to become a little more complex:

```javascript
merge : [
    {
        "constants/observer" : {
            overwrite : false
        }
    }
]
```

What if you only want certain methods?

```javascript
merge : [
    {
        "constants/observer" : {
            methods : [ "methodOne", "methodTwo" ]
        }
    }
]
```

What if you want everything except one or more?

```javascript
merge : [
    {
        "constants/observer" : {
            ignore : [ "methodOne" ]
        }
    }
]
```












