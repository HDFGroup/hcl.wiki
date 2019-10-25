The HCL workflow is heavily inspired by the [gitflow workflow](https://datasift.github.io/gitflow/IntroducingGitFlow.html). The branches and their purposes are described below.

## master

The purpose of the `master` branch is solely to hold tagged releases. Once a `release` branch is fully tested and stable, it will be merged into the `master` branch, and the commit will be tagged with a version number like `major.minor.bugfix`. A release tarball will then be created and hosted on the [releases](https://github.com/HDFGroup/hcl/releases) page. HCL follows [Semantic Versioning](https://semver.org/), so realize that after the `1.0.0` release, a backwards-incompatible API change will require incrementing the major version number.

## release

Once the `dev` branch is stable enough for a release, we will create a `release/<major.minor.bugfix>` branch. At that point, only bugfixes will be merged to this branch. Once all issues are resolved, the branch will be merged to `master` and tagged as a release.

## dev

The `dev` branch is where regular development happens. It is the default branch, and the main view of the repository. Most pull requests should be made to the `dev` branch from a `feature` (see below) branch. All pull requests to `dev` will be expected to pass the tests on Travis before being merged. This ensures that `dev` is always in a working state. 

## feature

Feature branches are where most features and fixes will be developed. To begin a feature or bugfix, make sure your fork's `dev` branch is in sync with the upstream `dev`, and create a branch off of `dev` with your username and a description of the feature or bugfix. For example:

``` bash
$ git checkout -b chogan/cool_new_feature dev
```

Once the feature is ready, submit a pull request to the `dev` branch.

## experimental

The `experimental` branch is where people working on new research or papers can add experimental features. The workflow is similar to the `feature` branch workflow, but instead of opening a PR against `dev` it should be opened against `experimental`. If an experimental feature is determined to be beneficial enough to warrant inclusion into a release, an HCL maintainer will merge that feature from `experimental` into `dev`. Before starting work on an experimental feature, please make sure that the `experimental` branch includes the latest changes from `dev`. If it's out of date, please request that a maintainer sync the branches.