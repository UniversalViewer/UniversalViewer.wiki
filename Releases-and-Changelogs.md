Install https://github.com/conventional-changelog/conventional-changelog-cli

Use 

- `docs(title): description`
- `chore(title): description`
- `fix(title): description`
- `feat(title): description`

for significant commits that you want to appear in the CHANGELOG.md.

When ready to do a release:

1. check that travis is green for current commits.
2. bump the package.json and bower.json versions.
3. `grunt build`
4. `cd examples`, `git add -A`, `git commit -m "build"`, `cd ..`
5. `conventional-changelog -p angular -i CHANGELOG.md -s`
6. `git add -A`
7. `git commit -m "chore(release): vm.m.p"`
8. `git push origin master`
9. create release on github, copy `CHANGELOG.md` into release notes.
10. `npm publish`

