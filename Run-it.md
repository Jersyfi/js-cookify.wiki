The Cookify class is exported so you can import it by requiring it.

```javscript
const { Cookify } = require('cookify');
```

You have two options to simply start with this project.

```javscript
window.top.cookify = new Cookify({
    'run': true,
});
```

```javscript
window.top.cookify = new Cookify();
cookify.run();
```