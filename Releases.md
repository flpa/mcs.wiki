This page roughly explains the steps to release a new version of MCS.

## General Info
### Version pattern
We're using the standard version pattern `vMAJOR.MINOR.FIXPACK`, e.g. `v1.0.1`.
Text suffixes for intermediate releases are allowed, e.g. `v1.0.1-alpha1` or `v2.4.0-beta2`.
### Snapshots
Between releases, MCS is labelled as 'snapshot' by appending `-SNAPSHOT` to the next logical version number. This is common practice in the Maven community and has the benefit that if a developer creates a release package (zip, tar...) without a proper release, the package is automatically labelled as snapshot and therefore 'unfinished'.

This means that the 'next version' while following the automated release process below should always be set to a snapshot version. For example, for the release of v1.2.0, gradle would prompt for a 'version' and a 'next version'. 'version' should be `v1.2.0`, and 'next version' should be `v1.2.1-SNAPSHOT`. Gradle will do its best to guess these version numbers automatically.

## Pre-requesits
- All issues of the version have been solved.
- The new version has been thoroughly tested on `develop`.
- You'll need to know the version should want to release (major, minor, fixpack)
- Change to the master branch
- Merge the tested state: `git merge --no-ff develop`
- Local git status needs to be clean (no untracked files, unstaged changes, unpushed commits)

## Steps
Not the whole release process is automated via Gradle.
Gradle can take care of creating the Git version tags and increase version numbers in the gradle properties.

### Commandline (Git tags)
- `gradle release` starts the automated Git-release
- Gradle recommends a new release version (e.g. `v0.6.2`), sometimes this needs to be altered e.g. when doing a major release. That's because Gradle bases the recommended version on the current snapshot version.
- Gradle prompts for the next verion - please refer to the section 'Snapshots' above
- after the release:
- `git checkout develop`
- `git merge master`
- `git checkout develop`

### Browser (Github release)
- https://github.com/flpa/mcs/releases/new
- Select tag created by Gradle (e.g. v1.0.0-alpha1)
- enter release description
- upload the zip package created by gradle (`build/distributions/`)