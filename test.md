Extensions Tutorial
=

This guide is aimed at developers with some experience in JavaScript, Node.js, Git, and ideally, but not necessarily, TypeScript. In it we will construct a new extension and module for the Universal Viewer.

----------


What are Extensions and Modules?
-

The Universal Viewer (UV) is a shell application with this set of UI regions: 

- header panel
- left panel
- center panel
- right panel
- footer panel

These regions contain modules e.g. [uv-seadragoncenterpanel-module](https://github.com/UniversalViewer/universalviewer/tree/master/src/modules/uv-seadragoncenterpanel-module). Extensions are customised collections of modules that enable the UV to display a particular form of media.

The Born Digital Extension
-

This guide will take you through the steps necessary to construct a new extension named `uv-borndigital-extension`.

As of writing this guide, this extension did not exist in the UV repository. Once we have the UV project set up, we will delete the associated files/folders so you may start afresh.

###Setup

[Fork](https://help.github.com/articles/fork-a-repo/) the UV to your own Github profile.


----------


Follow the [setup instructions](https://github.com/UniversalViewer/universalviewer/blob/master/README.md#first-time-setup).


----------


In Git Bash, create a new branch called "borndigital":

    git checkout -b borndigital


----------


Create the following files and directories:

├── config
│   └── en-GB.json
├── l10n
│   └── en-GB.json 
├── theme
│   └── theme.less 
├── dependencies.js
├── extension.ts
├── iBornDigitalExtension.ts
├── iBornDigitalProvider.ts
└── provider.ts