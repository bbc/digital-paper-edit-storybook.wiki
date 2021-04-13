# Release process for storybook

Where does the Travis job?

On every commit to branch:
1. Lint & test - see [ticket](https://github.com/orgs/bbc/projects/54#card-58874943) for Firebase (need to create one for Storybook)

On branch before merging:

2. Bump version number of package (using [npm version](https://docs.npmjs.com/cli/v6/commands/npm-version))
3. Update CHANGELOG.md with one sentence description and ref to issue #

On merge to master:

4. Squash and merge down to one commit with ref to issue #

After merge, on master:

5. Build dist folder, copy modified package.json (without react deps) and publish to NPM reg - script needed
6. Tag commit with version number and create Github release - manual?