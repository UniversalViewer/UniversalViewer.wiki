In your fork (British Library used as example):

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

Then download bltesters.azurewebsites.net/uv-m.m.p.zip