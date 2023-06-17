Archetype should act as a gateway to your JS files. JS files should correspond to your HTML or PHP pages (or whatever type of markup or templating language is being used)

Typically I like to use JS modules that I import other modules into. It can get somewhat annoying to manage all of these imports if changes are made to file names or directories. Archetype will load in all required instances your page will need. The idea is to keep all imports in one file to eliminate the hassle of having to change paths or names in multiple files.

# Entry Point File

Let's start with a `main.js` for example.

```javascript
import "@te5seract/archetype";

export default class Main extends Archetype {
    constant () {}
    
    globals () {}

    pages () {}

    env () {}
}
```

This file is the entry point for all JavaScript imports.
Each import is passed into one of the above methods, wrapped up in a watcher so that everything can be evaluated simultaneously.