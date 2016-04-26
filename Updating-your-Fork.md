This uses the British Library's fork as an example. Replace `bltesters` with `master`, `gh-pages`, or whatever branch you are using to contain your examples. The BL have an azure website set up to preview their changes watching the `bltesters` branch, but it's also possible to host your examples on github pages (this is how http://universalviewer.io/examples works).

In your fork:

    git fetch upstream

    git checkout dev

    git merge upstream/dev

    git status

There may be conflicts at this stage. Usually the contents of the `/dist` directory. Continue to do a build:

    grunt build

    git status

The `/dist` directory should have been replaced with a new build. Resolve any remaining conflicts manually.

    cd examples

    git add -A

    git commit -m "build"

    git push origin bltesters

    cd ..

    git add -A

    git commit -m "merged upstream"

    git push origin dev

Then download http://bltesters.azurewebsites.net/uv-m.m.p.zip