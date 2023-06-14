Let's have a look at the page type class, these are the crux of the Archetype framework.

```javascript
export default class Home {
    // route
    config_ () {
        return {
            name : "home"
        };
    }

    $home () {}
}
```