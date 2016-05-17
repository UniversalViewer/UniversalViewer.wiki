This uses the British Library's fork as an example. Replace `bltesters` with `master`, `gh-pages`, or whatever branch you are using to contain your examples. The BL have an azure website set up to preview their changes watching the `bltesters` branch, but it's also possible to host your examples on github pages (this is how http://universalviewer.io/examples works).

In your fork:

    git fetch upstream

    git checkout dev

    git merge upstream/dev

At this point you might see a `Warning: Failed to merge submodule examples (commits not present)` message.
This will happen if you are using your own custom examples submodule and is nothing to worry about. You may also get conflicts in the `bower.json` if you are using custom themes or if the build version has changed, you may also need to check `package.json`, `src/_Version.ts`, and `src/lib/embed.js` for build version conflicts. If your version of the UV is ahead/behind of the upstream and builds have been done, the contents of the `/dist` directory will conflict. This will overwrite the `/dist` directory and therefore the conflicts within it.
It may be necessary to sync your bower and npm libraries. Run:

    npm install

    bower install

    grunt sync

Once you have resolved any other remaining conflicts, continue to do a build.

    grunt build

    git status

There should now be no other conflicts.

    cd examples

    git add -A

    git commit -m "build"

    git push origin bltesters

    cd ..

    git add -A

    git commit -m "merged upstream"

    git push origin dev

Then download http://bltesters.azurewebsites.net/uv-m.m.p.zip