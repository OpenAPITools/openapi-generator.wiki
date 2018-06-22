The OpenAPI Generator project works on multiple versions in parallel:

* upcoming patch release
* next minor release containing breaking changes with fallback
* next major release containing breaking changes with no fallback

## Branches

To support several versions, several branches are used:

<img width="800" alt="openapi-generator_branches" src="https://user-images.githubusercontent.com/1222165/41759356-5a886c12-75ee-11e8-8314-2ede8aa096ec.png">


Status in June 2018:

* [`master`](https://github.com/OpenAPITools/openapi-generator/tree/master) branch is for upcoming patch releases (`3.0.1`, `3.0.2`, `3.0.3`, ...)
* [`3.1.x`](https://github.com/OpenAPITools/openapi-generator/tree/3.1.x) branch for the next minor release
* [`4.0.x`](https://github.com/OpenAPITools/openapi-generator/tree/4.0.x) branch for the next major release


### Merge direction

To port changes from one branch to an other, the merge direction is always from the lowest version to the newer.

Example:

* Merge `master` branch into `3.1.0` branch
* Merge `3.1.0` branch into `4.0.0` branch

Those merge commits are done regularly by the core team.

Merge commit is kept in the history in order to facilitate merge conflict resolution.


### Merging back on master

When we want to jump on the next version, the working branch is merged back:

<img width="800" alt="Merge back" src="https://user-images.githubusercontent.com/1222165/41759450-ebadb738-75ee-11e8-86e1-9bd45423571f.png">

Example (end of June 2018):

* When we drop the support for `3.0.x`, we'll merge `3.1.x` back into `master`:
  - There will be one last `3.0.x` release : `3.0.3` (orange commit)
  - Then we merge `3.1.x` into `master`, on the master branch the version is updated to `3.1.0-SNAPSHOT`
  - The `master` branch is now use to do the next `3.1.0` release and then weekly bugfix releases: `3.1.1`, `3.1.2` ...
  - We can create the `3.2.x` branch to work on the next minor release `3.2.0-SNAPSHOT`


## How-to: create merge commits

Be careful of the merge direction.
Keep merge commits as part of the history (no squash, ...).

Example for `master` -> `3.1.x` branch:

```
git fetch
git checkout origin/3.1.x -B 3.1.x
git merge origin/master
```

Review the merge commit.
You can run some checks locally `mvn clean verify`, `bin/utils/ensure-up-to-date`...

```
git push
```

### Solving conflicts during merge

> TODO, add useful git command, inspired by the discussion in https://github.com/OpenAPITools/openapi-generator/issues/245


## Necessary steps when a new working branch is created

* Edit the [`if` condition in the `.travis.yml` file](https://github.com/OpenAPITools/openapi-generator/blob/4664c07034fac99cfb6354fae6301d85f4f96810/.travis.yml#L115) to allow the working branches to do a `mvn deploy` of the artifacts
* Set it as protected branch in the GitHub configs
* Update readme (branch list, badges…)
