This guide will show you how to set up and run the Universal Viewer on your computer and create your own theme.

###Setup

First fork the UV to your github profile.

https://github.com/UniversalViewer/universalviewer

Then follow the 'First Time Setup' instructions in the Universal Viewer's readme.

Now, inside the `universalviewer` directory, run:

`grunt serve`

This will do a debug build of the viewer and opens a browser window at this address:

`http://localhost:8001/examples/`

###Theming

The UV uses [bower](http://bower.io/) to manage themes. If you look in the `bower_components` directory, you can see the default themes installed. After installing they are copied to the `src/themes` directory.

These are named after the locale they support as each language has its own unique screen real-estate and text-flow requirements.

Fork the `uv-en-GB-theme` found here: https://github.com/UniversalViewer/uv-en-GB-theme to your Github profile.

Now clone it to your desktop as you normally would for any Github repo.

Back in the UV project, update `bower.json` to include the path to your forked theme, e.g:

    "dependencies": {
        "uv-cy-GB-theme": "UniversalViewer/uv-cy-GB-theme",
        "uv-en-GB-theme": "UniversalViewer/uv-en-GB-theme",
        "uv-custom-theme": "mygithubprofile/uv-en-GB-theme"
    }

In `src/extensions/uv-seadragon-extension/config/en-GB.json` change the `options.theme` property to `uv-custom-theme`. **Note** this is not the recommended way to customise a fork of the UV. Normally you would use the `data-config` to do this: https://github.com/UniversalViewer/universalviewer/wiki/Embedding#data-config

Now run:

    grunt serve

You will notice at the top of the viewer there is a dark grey bar with navigation controls. We will create our own theme that sets the background colour to a lighter shade.

Back in your forked theme project, open `/theme.less`

Change

    .headerPanel{
        position: relative;
        background-color: @panel-dark-bg;
        height: 40px;
    }
    
to

    .headerPanel{
        position: relative;
        background-color: @panel-light-bg;
        color: #000;
        height: 40px;
    }

We have changed the `background-color` to use the variable `@panel-light-bg` (see `variables.less`), and changed the text color to `#000` to make it visible.

Commit your changes to the forked theme and push.

Now return to the UV project and run:

    bower update

This will get the latest copy of your theme and copy it to `src/themes`.

Now run:

    grunt

and when finished compiling, refresh `http://localhost:8001/examples/` to see the changes.

Let's alter the settings button, In Photoshop, create a new 30x30px image. Draw 3 horizontal lines in black on a grey background and "save to web" as a png with transparent background. Name it `settings.png`.

In your forked theme, copy `settings.png` to `img/settings.png`.

As before, commit and push your changes to the forked theme, then in the UV project run `bower update`. Refresh the browser to see the new settings image.

Any image for any module can be overridden using this method. The images contained in `uv-pagingheaderpanel-module/img` are just defaults. If we wanted to override `uv-pagingheaderpanel-module/img/first.png` we could save a new `first.png` to `img/first.png` in the forked theme and in `header-panel.less` we could set:

    .headerPanel{
        .first{
            background: url('@{img-path}first.png') no-repeat;
        }
    }

the `@img-path` variable is scoped to the main theme (see `theme.less`) so the image path resolves to `img/first.png`.