### Summary

From 7 April 2022 on, for releases git tags are used which conform to `<version>` being a semantic version, e.g., `1.2.4` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/)) in, e.g., `harbour-storeman-installer-1.2.4-1.13.1.jolla.armv7hl.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 1.2.4` and `Release: <release>`, but the release is overwritten later in the build process.

The `<release>` is comprised of `{alpha|beta|rc|release}` postfixed by a natural number ≥ 1, e.g., `beta3`.  `{alpha|beta|release}` indicates the status of the software.  Other identifiers such as `adud` may be used to *not* trigger a build at GitHub and OBS, when configured accordingly.

Because alpha, beta and release versions are tagged the same (just `<version>`), the version number must be stubbornly increased for GitHub for all {alpha|beta|rc|release} versions to achieve the correct order of releases; i.e., solely increasing the `<release>` is not sufficient!


### Analysis of `tar_git`

[Documented at the Storeman Wiki](https://github.com/storeman-developers/harbour-storeman/wiki/Git-tag-format#analysis-of-tar_git).