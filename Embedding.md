When clicking on the UV's embed button in the footer you will see a dialogue similar to those provided by video sharing sites that allows you to copy and paste some code to embed the player in your own site.

```
<div class="uv" data-locale="en-GB:English (GB)" data-config="" data-uri="http://wellcomelibrary.org/iiif/b18035723/manifest" data-sequenceindex="0" data-canvasindex="0" data-zoom="-0.3587,0,1.7173,1.3791" data-rotation="0" style="width:640px; height:480px; background-color: #000"></div>
<script type="text/javascript" id="embedUV" src="http://universalviewer.azurewebsites.net/build/uv-1.1.0/js/embed.js"></script><script type="text/javascript">/* wordpress fix */</script>
```

This consists of a div with data attributes:

* __data-locale__: The default language. This can be a comma separate list of (supported) locales in order of precedence. Currently the NLW branch of the UV contains the cy-GB (Welsh) internationalisation json file.
* __data-config__: An optional path to a config json file to override the default configuration.
* __data-uri__: The path to the IIIF manifest.
* __data-sequenceindex__: The initial sequence within the manifest to display.
* __data-canvasindex__: The initial canvas to display.
* __data-zoom__: An attribute specific to the [OpenSeadragon extension](https://github.com/UniversalViewer/universalviewer/tree/master/src/extensions/uv-seadragon-extension) that specifies the initial zoom level.

Plus an embed.js script tag which handles creating the iframe to bootstrap the UV within the containing div.

IIIF Presentation API docs: http://iiif.io/api/presentation/2.0/