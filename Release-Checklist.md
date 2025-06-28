This is an internal checklist of things not to forget before releasing a new PrivateBin version.

## Preparations

1. update [README.md](https://github.com/PrivateBin/PrivateBin/blob/master/README.md), [CHANGELOG.md](https://github.com/PrivateBin/PrivateBin/blob/master/CHANGELOG.md), [CREDITS.md](https://github.com/PrivateBin/PrivateBin/blob/master/CREDITS.md) and [doc/Installation.md](https://github.com/PrivateBin/PrivateBin/blob/master/doc/Installation.md)
1. increment version number: `make increment VERSION=1.2.3`
1. rerun a full phpunit test suite: `make test`
1. manually retest key functions on a site with the latest code, especially looking for visual glitches.
1. update SRI hashes, which is necessary after incrementing the version number in the JS sources
1. test `git archive` generation, it should not contain directories `tst` or `doc`. Things that should be ignored can be configured in [.gitattributes](https://github.com/PrivateBin/PrivateBin/blob/master/.gitattributes)

## Release

1. tag latest release as a signed tag, push it to github, sign the release archives and update the release page with the latest CHANGELOG.md entry: `make sign VERSION=1.2.3`
1. generate coverage reports & API docs using `make coverage doc` and publish into the [pelican repository](https://github.com/PrivateBin/privatebin.info-pelican)
1. check that [configuration](Configuration) wiki page is still up to date
1. update screenshots for all templates and replace those on the [template](Templates) wiki page
1. Update frontpage of the [project site](https://privatebin.info/) based on README.md in the [pelican repository](https://github.com/PrivateBin/privatebin.info-pelican)
1. update the docker containers
1. update the [stable demo](https://privatebin.net/) site
1. announce the release
1. update the version in [helm-chart/charts/privatebin/Chart.yaml](https://github.com/PrivateBin/helm-chart/blob/master/charts/privatebin/Chart.yaml#L3)