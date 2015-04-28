This is a script for the [demo-site](https://github.com/UniversalViewer/demo-site) of the Universal Viewer.

* [About](https://github.com/UniversalViewer/universalviewer/wiki/About)

* [Embedding](https://github.com/UniversalViewer/universalviewer/wiki/Embedding)

* Copy the example code from the embedding example and add to `index.html`

* All instances of the UV wherever hosted use the same embed code, the only difference is that url params get updated when on the home domain (if a single instance). Show the zoom params updating on http://universalviewer.azurewebsites.net and not on demo-site.

* Embed a zoomed-in page under the existing UV.

* Download release 1.1.0 from github and unzip it in the root of demo-site.

* Change the embed.js path to release version:

    ```
        <script type="text/javascript" id="embedUV" src="/uv-1.1.0/js/embed.js"></script>
    ```

* Delete the first UV instance and note how the URL hash parameters reappear when zooming.

* Browse to http://nlw.azurewebsites.net. Note that this uses a different theme with logo. It also has a different pagingHeaderPanel config with `localeToggleEnabled=true`.

* Go back to http://universalviewer.azurewebsites.net, open the config editor and change `localeToggleEnabled` to `true`.

* Copy the generated JSON. Create a new `/my-config.json` file in demo-site and paste the JSON into it.

* Set the `data-config` path of the UV to `/my-config.json`. Note how the locale toggle button has appeared.