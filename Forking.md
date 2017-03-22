https://help.github.com/articles/fork-a-repo/

## Changing the examples submodule to your own fork

In the universalviewer repository:

- Change the url entry in the [submodule "examples"] section of .gitmodules
- Change the url entry in the [submodule "examples"] section of .git/config
- Change the url entry in the [remote "origin"] section of .git/modules/examples/config

run `git submodule update`