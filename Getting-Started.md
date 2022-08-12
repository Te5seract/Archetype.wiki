Archetype should act as a gateway to your JS files. JS files should correspond to your HTML or PHP pages (or whatever type of markup or templating language is being used)

Typically I like to use JS modules that I import other modules into. It can get somewhat annoying to manage all of these imports if changes are made to file names or directories. Archetype will load in all required instances your page will need. The idea is to keep all imports in one file to eliminate the hassle of having to change paths or names in multiple files.

# Entry Point File

This is Archetype in its most basic form.

The load() method takes an array as an argument and objects as the elements.

```javascript
// main.js

// pages
import Home from "./pages/Home.js";
import About from "./pages/About.js";

new Archetype(function () {
    this.load([
        { scope : Home },
        { scope : About }
    ]);
});
```

## Requiring in Page Specific Libraries

```javascript
// main.js

// pages
import Home from "./pages/Home.js";
import About from "./pages/About.js";

// components
import HomeBanner from "./components/HomeBanner.js";

new Archetype(function () {
    this.load([
        {
            scope : Home,
            use : [
                { homebanner : HomeBanner }
            ]
        },
        { scope : About }
    ]);
});
```

In the above example only the Home page will be able to use the _HomeBanner_ component

## Requiring in JS For All Pages

The use() method takes an array as an argument with objects as the elements.

```javascript
// main.js

// helpers
import Helper from "./classes/Helper.js";

// pages
import Home from "./pages/Home.js";
import About from "./pages/About.js";

// components
import HomeBanner from "./components/HomeBanner.js";

new Archetype(function () {
    this.use([
        { helper : Helper }
    ]).load([
        {
            scope : Home,
            use : [
                { homebanner : HomeBanner }
            ]
        },
        { scope : About }
    ]);
});
```