In order to use Cookify to toggle scripts on and off you need to modify your script tags like below.

```html
<script text="text/plain" src="example.js" cookify="necessary"><script>
```

In case you modifyed the name of Cookify inside the `cookify.init()` you need to apply this name also to your script tags.

```javscript
window.top.cookify = new Cookify({
    'init': {
        'name': 'gdpr',
    }
});
```

```javscript
window.top.cookify = new Cookify();
cookify.init({
    'name': 'gdpr',
});
```

```javscript
window.top.cookify = new Cookify();
cookify.name = 'gdpr';
```

```html
<script text="text/plain" src="example.js" gdpr="necessary"><script>
```