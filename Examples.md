## Example
Easy to use examples for customizing Cookify.\
First method.

```javascript
window.top.cookify = new Cookify({
    'init': {
        'view': {
            'info': {
                'header': 'We use Cookies',
                'text': 'We use cookies to provide and secure our websites, as well as to analyze the usage of our websites, in order to offer you a great user experience.',
            },
            'manage': {
                'header': 'Manage Cookies',
                'text': 'To learn more about our use of cookies see our <a href="#" target="_blank">Privacy Policy</a>.',
            },
            'button': {
                'svg': 'cookie',
            },
        },
        'cookies': {
            'necessary': {
                'name': 'Necessary',
                'desc': 'Are necessary to run the website',
            },
            'analytics': {
                'name': 'Analytics',
                'desc': 'To analyse the website traffic',
            },
        },
    },
    'run': true,
});
```

Second method.

```javascript
window.top.cookify = new Cookify();

cookify.init({
    'view': {
        'info': {
            'header': 'We use Cookies',
            'text': 'We use cookies to provide and secure our websites, as well as to analyze the usage of our websites, in order to offer you a great user experience.',
        },
        'manage': {
            'header': 'Manage Cookies',
            'text': 'To learn more about our use of cookies see our <a href="#" target="_blank">Privacy Policy</a>.',
        },
        'button': {
            'svg': 'cookie',
        },
    },
    'cookies': {
        'necessary': {
            'name': 'Necessary',
            'desc': 'Are necessary to run the website',
        },
        'analytics': {
            'name': 'Analytics',
            'desc': 'To analyse the website traffic',
        },
    },
});

cookify.run();
```

Third method.

```javascript
window.top.cookify = new Cookify();

cookify.initViewInfo({
    'header': 'We use Cookies',
    'text': 'We use cookies to provide and secure our websites, as well as to analyze the usage of our websites, in order to offer you a great user experience.',
});

cookify.initViewManage({
    'header': 'Manage Cookies',
    'text': 'To learn more about our use of cookies see our <a href="#" target="_blank">Privacy Policy</a>.',
});

cookify.initViewButton({
    'svg': 'cookie',
});

cookify.cookies({
    'necessary': {
        'name': 'Necessary',
        'desc': 'Are necessary to run the website',
    },
    'analytics': {
        'name': 'Analytics',
        'desc': 'To analyse the website traffic',
    },
})

cookify.run();
```

This CSS Example is for customizing the styling of Cookify.

```stylesheet
.cookify.modal {
  width: 0;
  height: 0;
  overflow: unset;
}

.cookify .modal-dialog {
  position: relative;
  width: auto;
  margin: .5rem;
  pointer-events: none;
  position: fixed;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 1030;
  float: left !important;
}

.cookify .modal-content {
  background-color: #000000;
  color: #ffffff;
  -webkit-box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
          box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
  border-radius: 0 !important;
  padding: 1rem !important;
}

.cookify .modal-header, .cookify .modal-footer {
  border: 0 !important;
}

.cookify .modal-body {
  padding-top: 0 !important;
}

@media (min-width: 576px) {
  .cookify .modal-dialog {
    max-width: 500px;
    margin: 1.75rem auto;
    max-width: 300px;
    margin: 1rem !important;
  }
}
```