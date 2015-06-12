This guide will show you how to set up and run the Universal Viewer on your computer and create your own theme.

###Setup

First fork the UV to your github profile.

Then follow the 'First Time Setup' instructions in the Universal Viewer's readme:

https://github.com/UniversalViewer/universalviewer

Now, inside the `universalviewer` directory, run:

`grunt serve`

This will do a debug build of the viewer and opens a browser window at this address:

`http://localhost:8001/examples/`

###Theming

The UV uses bower to manage themes. If you look in the `bower_components` directory, you can see the default themes installed. After installing they are copied to the `src/themes` directory.

These are named after the locale they support as each language has its own unique screen real-estate and text-flow requirements.

Fork the uv-en-GB-theme found here: https://github.com/UniversalViewer/uv-en-GB-theme to your Github profile.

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

You will notice at the top of the viewer there is a light grey bar with navigation controls. We will create our own theme that sets the background colour to a darker shade.

If you examine the `universalviewer/src/themes/en-GB-theme` directory, you can see that this is a git submodule (https://github.com/UniversalViewer/en-GB-theme). In your terminal, navigate into this directory `cd src/themes/en-GB-theme` and checkout a new branch called "tutorial":

`git checkout -b tutorial`

Now open `src/themes/en-GB-theme/theme.less`

Change

    .headerPanel{
        position: relative;
        background-color: @panel-light-bg;
        height: 40px;
    }
    
to

    .headerPanel{
        position: relative;
        background-color: @panel-dark-bg;
        color: #fff;
        height: 40px;
    }

We have changed the `background-color` to use the variable `@panel-dark-bg` (see `variables.less`), and changed the text color to `#fff` to make it visible.

Now run:

`grunt`

and when finished compiling, refresh `http://localhost:8001/examples/` to see the changes.

Let's alter the settings button, In Photoshop, create a new 30x30px image. Draw 3 horizontal lines in a light shade of grey and save to web as a png with transparent background. Name it `settings.png`.

Now copy `settings.png` to `src/themes/en-GB-theme/img/` and refresh the browser.

Any image for any module can be overridden using this method. The images contained in `uv-pagingheaderpanel-module/img` are just defaults. If we wanted to override `uv-pagingheaderpanel-module/img/first.png` we could save a new `first.png` to `src/themes/en-GB-theme/img/` and in `src/themes/en-GB-theme/header-panel.less` we could set:

    .headerPanel{
        .first{
            background: url('@{img-path}first.png') no-repeat;
        }
    }

the `@img-path` variable is scoped to the main theme (see `theme.less`) so the image path resolves to `src/themes/en-GB-theme/img/first.png`.