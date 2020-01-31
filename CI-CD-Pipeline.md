This repository is fully set-up for Continuous Integration and Deployment from local development all the way to release to NPM.

# Local Development

## Manual Code Quality Assurance

Code quality is maintained with linting and testing tools (`eslint`, `stylelint` & `jest`).

Available lint/test scripts:

```bash
# lint/fix TypeScript, JavaScript, & JSON files
yarn lint
yarn lint:fix

# lint CSS files
yarn lint:css

# run tests
yarn test
yarn test:watch
```

## Automated Code Quality Assurance via Git Hooks

Using tools like `husky`, `lint-staged`, `commitlint` & `commitizen`, an automated pipeline is **always** triggered whenever a developer initiates a `git commit`.

Aside from running lint and tests **ONLY** on the staged files, this pipeline will also lint the commit message itself, to make sure it follows [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). To ease the burden on the developer, the CLI will guide her towards building a compliant commit message.

If any of these fail, the Git commit is aborted.


# Travis CI/CD Pipeline

## Pull Requests

If an PR is created wit any of the branches specified in the repo's `.releaserc.json` file (i.e. `master`, `next`, `next-major`, `beta`, `alpha`, `2.0.1`) as its destination, Travis CI will be triggered on the PR's source branch.

This will create a virtual environment within Travis's servers, which will run all lint and tests scripts inside it. On Travis dashboard, this will be indicated as a job named `test`.

If the job fails (i.e. any lint or test script fails), it will block merging of the PR, unless overridden by an admin or any succeeding commit makes the job succeed. This is to ensure that no bugs get integrated to any of the project's major branches.

Any succeeding commit pushed into the PR's source branch will trigger Travis CI. Thus, commits can be continually pushed into the branch until the Travis CI job succeeds.

Currently, a PR cannot also be merged without code review approval from any of the admins, even if all of Travis's jobs succeed.

A PR will and should never initiate releases.

## Merging Pull Requests

Once a PR is successfully merged into any of the major branches specified in `.releaserc.json`, both Travis CI & CD will be triggered on that branch.

Same as described above, it will trigger a job named `test`.

In addition, if the `test` job succeeds, it will trigger a job named `release`.

The `release` job also creates a new virtual environment that will initiate `yarn release`, which essentially uses a tool called `semantic-release` to deploy the library into [NPM](https://www.npmjs.com/).

(If either `test` or `release` fail, the current version will not be released.)

The release version will be tagged according to the Git commit (as formatted with Conventional Commits discussed above, which in turn follows [Semantic Versioning](https://semver.org/)) and which branch the pipeline is currently on.

For example, a merge into `alpha` will trigger an alpha release. 

`alpha` and `beta` branches don't trigger semantic versioning.

A merge into `master` will trigger semantic versioning: a major release (i.e. from `2.x.x` to `3.0.0`). A "feature" commit will trigger a minor release (i.e. from `2.0.0` to `2.1.0`). And a "fix" commit will trigger a patch release (i.e. from `2.0.0` to `2.0.1`).

If you wish to change the behavior of the releases, you may do so inside `.releaserc.json`. Please refer to [`semantic-release`'s documentation](https://semantic-release.gitbook.io/semantic-release/) for further information.

Lastly, `semantic-release` will also add a full log of the release to https://github.com/NoStackApp/no-stack/releases.

### Notes

Once `alpha` is ready for beta testing, it is best to create a PR and merge the whole branch directly into `beta`. And when `beta` is ready for production, create a PR and merge it directly into `master`. Making sure, of course, that all CI/CD pipelines are passing at every stage.