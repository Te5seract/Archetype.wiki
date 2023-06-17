Let's have a look at the page type class, these are the crux of the Archetype framework.

```javascript
export default class Home {
    config_ () {
        return {
            route : [ "/", "/home", "/index" ]
            name : "home"
        };
    }

    $home () {}
}
```