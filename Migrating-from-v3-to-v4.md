v4 is currently in development on the #webpack branch.

When moving from v3 to v4 please do the following:

- Use `assetsDir` instead of `root` in your config json
- Don't listen for the `uvLoaded` event in your page, you can initialise the UV directly (todo: update uv-hello-world)