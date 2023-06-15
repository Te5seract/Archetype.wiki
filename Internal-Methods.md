Once Archetype has instantiated the classes that it is required to, there will be a few internal methods at your disposal.

## route_()

Let's say you have a complex route, one in which you have some placeholder queries:

```javascript
export default class Profile {
    config_ () {
        return {
            name : "profile",
            route : [ "/profile/{user}" ]
        };
    }

    $profile () {
        // get the username from the URL
        this.route_().get("user");
    }
}
```

In the above example, the user's name will be returned.






