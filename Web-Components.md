# Polymer 3.0

Example: https://github.com/edsilv/polymer-test

`npm install @webcomponents/webcomponentsjs @edsilv/my-el --save`

UV OpenSeadragon extension `config.js`:

```
var c = require('../../../config');
var config = new c();

module.exports = {
    sync: {
        dependencies: {
            cwd: config.directories.npm,
            expand: true,
            flatten: true,
            src: [
                '@webcomponents/webcomponentsjs/webcomponents-bundle.js',
                '@edsilv/my-el/dist/my-el.js'
            ],
            dest: config.directories.uvSeadragonExtension + '/lib'
        }
    }
}
```

UV extension `dependencies.ts`:

```
define(function() {
    return function(formats: string[]) {
        return {
            sync: ['webcomponents-bundle', 'my-el']
        };
    }
});
```

Instantiate:

```
this.$amicomponent = $('<my-el name="ed"></my-el>');
```