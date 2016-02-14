This page roughly explains the steps to release a new version of MCS.

## General Info

## Pre-requesits
- All issues of the version have been solved.
- The new version has been thoroughly tested on `develop`.
- You'll need to know the version should want to release (major, minor, fixpack)
- Change to the master branch
- Merge the tested state: `git merge --no-ff develop`
-
- Local git status needs to be clean (no untracked files, unstaged changes, unpushed commits)

## Steps
Not the whole release process is automated via Gradle.
Gradle can take care of creating the Git version tags and increase version numbers in the gradle properties.

### Commandline (Git tags)
- **merge??**
- `gradle release` starts the automated Git-release
- Gradle recommends a new release version (e.g. `v0.6.2`), sometimes this needs to be altered e.g. when doing a major release. That's because Gradle bases the recommended version on the current snapshot version.

### Browser (Github release)
- https://github.com/flpa/mcs/releases/new
- Select tag created by Gradle