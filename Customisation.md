The Wellcome Player is written in [TypeScript](http://www.typescriptlang.org/), which has enabled a highly modularised approach to development using object-oriented concepts otherwise restricted to languages like C# or Java.

###Core

The Wellcome Player project [repository](https://github.com/wellcomelibrary/player) can be cloned and used with a deep zoom image pyramid created using [Deep Zoom Composer](http://www.microsoft.com/en-gb/download/details.aspx?id=24819). See [Deep Zoom Composer Example](https://github.com/wellcomelibrary/player/wiki/Deep-Zoom-Composer-Example) for a walk-through.

The set of core extensions and modules can be extended to provide extra functionality. This is exactly how the Wellcome Player itself is implemented. You can see the custom Wellcome extensions and modules listed [here](https://github.com/wellcomelibrary).

###Extensions

When loading a [data package](http://wellcomelibrary.org/package/b18035978), the player inspects the `assetType` property of the `assetSequences` node in order to ascertain which extension to create. In the case of the [Biocrats](http://wellcomelibrary.org/osplayer/b18035978) this will be `seadragon/dzi`.

An extension is an implementation of the player to deal with a particular file type. For the Biocrats the player is configured to use the [wellcomeplayer-seadragon-extension](https://github.com/wellcomelibrary/wellcomeplayer-seadragon-extension). This is configured in [app.ts](https://github.com/wellcomelibrary/player/blob/master/src/app.ts) along with which provider, config file and css file to use.

###Providers

The [Provider Model](http://en.wikipedia.org/wiki/Provider_model) is a pattern designed to keep data access within an abstracted layer that can easily be swapped out. The core player seadragon extension [provider](https://github.com/wellcomelibrary/player/blob/master/src/extensions/coreplayer-seadragon-extension/provider.ts) for example has a getDziUri method for retrieving the path to the asset's deep zoom pyramid. In this case, the data package itself contains the entire file uri, but providers could be written to create it on request where this data was not available directly.

###Modules

Modules are collections of functionality for a specific UI region within the player as defined in the [shell](https://github.com/wellcomelibrary/player/blob/master/src/modules/coreplayer-shared-module/shell.ts). The shell itself is located in the [coreplayer-shared-module](https://github.com/wellcomelibrary/player/tree/master/src/modules/coreplayer-shared-module) which provides a collection of features common to all player implementations.

If we examine the [coreplayer-seadragoncenterpanel-module](https://github.com/wellcomelibrary/player/tree/master/src/modules/coreplayer-seadragoncenterpanel-module) we can see that it defines a number of events, ui elements and methods to provide a seadragon zooming experience for a given asset.

If we examine the [coreplayer-seadragon-extension](https://github.com/wellcomelibrary/player/blob/master/src/extensions/coreplayer-seadragon-extension/extension.ts) we can see where this module is being instantiated in the `createModules` method, along with other modules that define the player's core functionality.

A new center panel module could be written instead that simply shows a link to the asset instead of loading it into an Open Seadragon viewer. See [Custom Module Example](https://github.com/wellcomelibrary/player/wiki/Custom-Module-Example) for a walk-through.