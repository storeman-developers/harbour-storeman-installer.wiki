### Summary

From 7 April 2022 on, for releases git tags are used which conform to `<version>` being a [semantic version](https://semver.org/), e.g., `1.2.4` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/) which provides solely the [`tar_git`](#analysis-of-tar_git) plug-in) in, e.g., `harbour-storeman-installer-1.2.4-1.13.1.jolla.armv7hl.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 1.2.4` and `Release: <release>`, but the release is overwritten later in the build process.

The `<release>` comprises one of `{alpha|beta|rc|release}` postfixed by a natural number greater or equal to 1, e.g., `beta3`.  `{alpha|beta|rc|release}` indicates the status of the software.  No other identifiers shall be used for any published version, but for the purpose of testing infrastructure other nonsensical identifiers as `adud` may be used, which do *not* trigger a build at GitHub and OBS, when configured accordingly; mind the sorting (`adud` < `alpha`).

Because alpha, beta, rc (release candidate) and release versions are tagged the same (just `<version>`), the version number must be stubbornly increased in the spec file and the corresponding git tag for all {alpha|beta|rc|release} versions to achieve the correct order of releases; i.e., solely increasing the `<release>` is not sufficient!


### Analysis of `tar_git`

[Documented at the Storeman Wiki](https://github.com/storeman-developers/harbour-storeman/wiki/Git-tag-format#analysis-of-tar_git).