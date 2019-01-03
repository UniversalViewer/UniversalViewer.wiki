# Polymer 3.0

Example: https://github.com/edsilv/polymer-test

`npm install @webcomponents/webcomponentsjs @edsilv/my-el --save`

UV extension `config.js`:

```
var c = require('../../../config');
var config = new c();

module.exports = {
    sync: {
        dependencies: {
            // all files that need to be copied from /node_modules to /src/extensions/uv-ami-extension/lib post npm install
            cwd: config.directories.npm,
            expand: true,
            flatten: true,
            src: [
                '@webcomponents/webcomponentsjs/webcomponents-bundle.js',
                '@edsilv/my-el/dist/my-el.js'
            ],
            dest: config.directories.uvAMIExtension + '/lib'
        }
    }
}
```

UV extension `dependencies.ts`:

```
define(function() {
    return function(formats: string[]) {
        return {
            async: ['MetadataComponent'],
            sync: ['webcomponents-bundle', 'my-el']
        };
    }
});
```

Instantiate:

```
this.$amicomponent = $('<my-el name="ed"></my-el>');
```