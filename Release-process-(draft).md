# Release process for Storybook

## On merge to master:

1. Squash and merge to one commit with ref to issue #

## After merge, on master:
2. Bump version number of package using [npm version](https://docs.npmjs.com/cli/v6/commands/npm-version):
```
npm version [major|minor|patch]
```
3. Update CHANGELOG.md with version, issue ref and one sentence description
4. Check out the changes to the `release` branch to run the Travis CI job. This runs the steps specified in .travis.yml then `npm publish`.
```
git checkout release
git merge master
git push
```
5. [Create a release](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository) on Github with the version number.