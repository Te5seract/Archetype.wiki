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

## route_ ()

The route method returns the route that the 