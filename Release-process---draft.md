# Release process for storybook

## On every commit to branch:

1. TODO: (Optional) Lint & test with Husky hook ([ticket](https://github.com/bbc/digital-paper-edit-storybook/issues/76))

## On merge to master:

2. Squash and merge to one commit with ref to issue #

## After merge, on master:

3. Update CHANGELOG.md (to be added) with version, issue ref and one sentence description
4. Bump version number of package using [npm version](https://docs.npmjs.com/cli/v6/commands/npm-version):
```
npm version [major|minor|patch]
```
5. Push to remote, with version tag added by npm version command:
```
git push --tags
```
(TODO: add `"postversion": "git push --tags"` to npm scripts to automate this step)

6. Check out the changes to the `release` branch to run the Travis CI job. This runs the steps specified in .travis.yml then `npm publish`.
```
git checkout release
git merge master
git push
```

6. [Create a release](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository) on Github with the version number.