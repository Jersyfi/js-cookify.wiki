# Get Started

## Setup

## Bootstrap
To get started first you need to insert the bootstrap css into the head of your html code.\
For more Information about bootstrap visit the [Documentation](https://getbootstrap.com/docs/4.5/).

```html
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z" crossorigin="anonymous">
```

## Cookify

Cookify can be installed by using npm install.\
Otherwise you can download and import the package by yourself.

```bash
npm i cookify
```

### Run it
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

### Initialization
You can customize Cookify by passing JSON data in three different ways.
First you can pass the data while constructing Cookify.
Secound you can call the a merged `init({ ... })` function.
Third you can access each component with its own `init...({ ... })` functions.

```javscript
window.top.cookify = new Cookify({
    'init': { ... }
});
```

```javscript
window.top.cookify = new Cookify();
cookify.init({ ... });
```

```javscript
window.top.cookify = new Cookify();
cookify.initName(' ... ');          // string
cookify.initExpire( ... );          // number
cookify.initSupport( ... );         // boolean
cookify.initViewInfo({ ... });      // object
cookify.initViewManage({ ... });    // object
cookify.initViewButton({ ... });    // object
cookify.initCookies({ ... });       // object
```

Following the object data structure is described what you can customize.

<table>
   <thead>
      <tr>
         <th scope="col">Name</th>
         <th scope="col" colspan="3">Structure</th>
         <th scope="col">Type</th>
         <th scope="col">Value</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td scope="row">name</td>
         <td colspan="3"></td>
         <td>string</td>
         <td></td>
      </tr>
      <tr>
         <td scope="row">expire</td>
         <td colspan="3"></td>
         <td>integer</td>
         <td>(in days)</td>
      </tr>
      <tr>
         <td scope="row" rowspan="2">support</td>
         <td colspan="3" rowspan="2"></td>
         <td rowspan="2">boolean</td>
         <td>true</td>
      </tr>
      <tr>
         <td>false</td>
      </tr>
      <tr>
         <td scope="row" rowspan="8">view</td>
         <td rowspan="6">info, manage</td>
         <td colspan="2">header</td>
         <td>string</td>
         <td></td>
      </tr>
      <tr>
         <td colspan="2">text</td>
         <td>html</td>
         <td></td>
      </tr>
      <tr>
         <td rowspan="4">button</td>
         <td>manage</td>
         <td rowspan="4">string</td>
         <td rowspan="4">(button name)</td>
      </tr>
      <tr>
         <td>accept</td>
      </tr>
      <tr>
         <td>save</td>
      </tr>
      <tr>
         <td>reject</td>
      </tr>
      <tr>
         <td rowspan="2">button</td>
         <td colspan="2">svg</td>
         <td>html</td>
         <td></td>
      </tr>
      <tr>
         <td colspan="2">text</td>
         <td>string</td>
         <td></td>
      </tr>
      <tr>
         <td scope="row" rowspan="2">cookies</td>
         <td rowspan="2">necessary (default), {cookie-type}</td>
         <td colspan="2">name</td>
         <td>string</td>
         <td></td>
      </tr>
      <tr>
         <td colspan="2">desc</td>
         <td>string</td>
         <td></td>
      </tr>
   </tbody>
</table>

1. name\
__type:__ string

2. expire\
__type:__ number (in days)

3. support\
__type:__ boolean\
__value:__ true, false

4. view\
__type:__ object\
__value:__ info, manage, button

    * info & manage\
__type:__ object\
__value:__ header, text, button

        * header\
__type:__ string

        * text\
__type:__ string

        * button\
__type:__ object\
__value:__ settings, accept, reject, save

            *  settings, accept, reject & save\
__type:__ string\

    * button\
__type:__ object\
__value:__ svg, text

        * svg\
__type:__ string
__preset:__ cookie, fingerprint
__default:__ cookie

        * text\
__type:__ string

5. cookies\
__type:__ object\
__value:__ necessary (default), {cookie-type}

    * necessary & {cookie-type}\
__type:__ object\
__value:__ name, desc

        * name & desc\
__type:__ string

### How to use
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