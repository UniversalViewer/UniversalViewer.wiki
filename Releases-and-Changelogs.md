Install https://github.com/conventional-changelog/conventional-changelog-cli

Use 

- `docs(title): description`
- `chore(title): description`
- `fix(title): description`
- `feat(title): description`

for significant commits that you want to appear in the CHANGELOG.md.

When ready to do a release:

1. bump the package.json and bower.json versions.
2. `grunt build`
3. `cd examples`, `git add -A`, `git commit -m "build"`, `cd ..`
4. `conventional-changelog -p angular -i CHANGELOG.md -s`
4. `git add -A`
5. `git commit -m "chore(release): vm.m.p"`
6. `git push origin master`
7. `create release on github`

