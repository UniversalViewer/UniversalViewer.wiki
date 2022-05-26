v4 is currently in development on the `#v4` branch.

See [v4 examples](https://github.com/UniversalViewer/universalviewer/wiki/UV-Examples)

When moving from v3 to v4 please do the following:

- There's no longer a `uvLoaded` event to listen for in your page, you can now initialise the UV directly.
<!--
- If you copy the contents of `node_modules/universalviewer/dist` into something other than the root of your project, you need to change the UV's `webpack.config.js` `publicPath` to match that folder's path, e.g. `publicPath: "my-uv/umd/"` and rebuild the UV using `npm run build`.
-->