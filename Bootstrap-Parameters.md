- **manifestUri**: string

  The [data-uri](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#data-uri-required) parameter passed by the embed code.

- **config**: string

  The [data-config](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#data-config) parameter passed by the embed code.

- **jsonp**: boolean

  The [data-jsonp](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#data-jsonp) parameter passed by the embed code.

- **isHomeDomain**: boolean

    If the UV is embedded on the same domain as its embed.js this is true, otherwise false. Useful for customising the UV interface e.g. showing an institution's logo when embedded outside the main site. If not embedded on the home domain, [hash parameters](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#hash-parameters) are not updated.

- **isReload**: boolean

    False when the UV first loads. An action requiring a reload such as changing the language sets this to true. Prevents the EasyXDM socket from being created more than once.

- **locale**: string
    
    The [data-locale](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#data-locale) parameter passed by the embed code.

- **embedDomain**: string

    The domain that the UV is embedded on. "wordpress.com" for example.

- **isOnlyInstance**: boolean

   True if there is only one instance of the UV on the embedding page. If false, [hash parameters](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#hash-parameters) are not updated.

- **embedScriptUri**: string

    The full uri of the embed.js used to embed the UV.

- **domain**: string

    The domain that embed.js is hosted on.

- **isLightbox**: boolean

   The [data-lightbox](https://github.com/UniversalViewer/universalviewer/wiki/Embedding#data-lightbox) parameter passed by the embed code.