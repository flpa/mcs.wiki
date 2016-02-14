This page roughly explains the steps to release a new version of MCS.

## Pre-requesits
- All issues of the version have been solved.
- The new version should be thoroughly tested.
- You'll need to know whether the new release sh
- Local git status needs to be clean (no untracked files, unstaged changes, unpushed commits)

## Steps
Not the whole release process is automated via Gradle.
Gradle can take care of creating the Git version tags and increase version numbers in the gradle properties.


### Commandline (Git tags)
- `gradle release` starts the automated Git-release
- Gradle recommends a new release version (e.g. `v0.6.2`), but
- `gradle distZip`

### Browser (Github release)
-