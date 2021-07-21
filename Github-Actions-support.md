This template provides an example of Github Actions support. It allows you to make builds automatically on each commit.

# Requirements

To setup build you first need to activate the license - https://game.ci/docs/github/activation.

# Build process

If your setup is correct now you can run manually from the Actions tab and it will be triggered automatically on each commit in the master branch. When the build is done, you can get the build from the action Artifacts section. You can modify build settings stored in .github/workflows/build.yml file.

Full documentation for build options can be found here - https://game.ci/docs/github/builder.