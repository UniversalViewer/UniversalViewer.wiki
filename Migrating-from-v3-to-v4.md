v4 is currently in development on the `#webpack` branch.

See [uv-hello-world@next](https://github.com/UniversalViewer/uv-hello-world/tree/next) for an example.

When moving from v3 to v4 please do the following:

- Use `assetsDir` instead of `root` in your UV config object.
- There's no longer a `uvLoaded` event to listen for in your page, you can now initialise the UV directly.
- If you copy the contents of `node_modules/universalviewer/dist` into something other than the root of your project, you need to change the UV's `webpack.config.js` `publicPath` to match that folder's path, e.g. `publicPath: "my-uv/uv-dist-umd/"` and rebuild the UV using `npm run build:dist`.