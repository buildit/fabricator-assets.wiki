# Requirements

A git GUI that supports Git Flow ([Tower](https://www.git-tower.com), [SourceTree](https://www.sourcetreeapp.com/)). You must enable [Git Flow](https://www.git-tower.com/help/mac/integration/git-flow) in your IDE to follow this guide.

# How to deploy

Make sure everything is in `develop` that you want to deploy. After that follow these steps to cut a release which Travis CI will automatically bundle up the dist.zip and place it in GitHub's [releases](https://github.com/buildit/fabricator-assets/releases) page.

1. Run start Git Flow release
    1. Name the release according to the [Semantic Versioning](semver.org) specification
1. Push the newly created release branch
1. Run finish Git Flow release
    1. Message should include what new features or changes are available (will be auto converted to the release message)
1. Push changes to `develop` and `master` branch
    1. Make sure push tags is enabled in your Git GUI
1. Jenkins will automatically deploy a release in the next 5 - 10 minutes
